# Banana.dev Integration Guide

This guide explains how to connect the Prompt Trap to Banana.dev for real image generation using Gemini-powered models.

## What is Banana.dev?

[Banana.dev](https://www.banana.dev/) is a serverless GPU inference platform that makes it easy to deploy and run machine learning models at scale. For the Prompt Trap, we'll use it to run image generation models.

## Prerequisites

1. **Banana.dev Account**: Create free account at https://www.banana.dev/
2. **Node.js 18+**: Already installed
3. **API Access**: Generate API key from Banana dashboard

## Step-by-Step Setup

### 1. Create Banana.dev Account

- Visit https://www.banana.dev/
- Sign up with email or GitHub
- Verify your account
- Navigate to Dashboard

### 2. Generate API Key

- In Banana Dashboard, go to API Keys section
- Click "Create New API Key"
- Copy the key and save it securely
- This is your `NEXT_PUBLIC_BANANA_API_KEY`

### 3. Deploy a Model

Banana offers pre-built model templates. To use image generation:

**Option A: Stable Diffusion (Recommended)**
- In Banana Dashboard, click "Create Template"
- Search for "Stable Diffusion"
- Click "Deploy"
- Choose GPU type (L40S recommended for faster generation)
- Click "Deploy to Production"
- Wait for deployment to complete (~2-3 minutes)
- Copy the **Model Key** from the deployment page

**Option B: Custom Model**
- If you have a custom PyTorch/TensorFlow model
- Follow Banana docs to containerize it
- Deploy using Banana CLI

### 4. Configure Environment Variables

Create `.env.local` in the project root:

```bash
NEXT_PUBLIC_BANANA_API_KEY=your_banana_api_key_here
NEXT_PUBLIC_BANANA_MODEL_KEY=your_stable_diffusion_model_key
NEXT_PUBLIC_GEMINI_API_KEY=optional_gemini_api_key
```

### 5. Update the Code

In `src/utils/imageGeneration.ts`, the `generateImageFromAPI` function is already configured for Banana.dev:

```typescript
export async function generateImageFromAPI(
  prompt: string
): Promise<GenerateImageResult> {
  const apiKey = process.env.NEXT_PUBLIC_BANANA_API_KEY;
  const modelKey = process.env.NEXT_PUBLIC_BANANA_MODEL_KEY;
  // ... rest of implementation
}
```

### 6. Integrate into Components

To use the real API instead of mock images, update `Stage2.tsx` and `Stage3.tsx`:

**Current (Mock):**
```typescript
const result = await generateImage(userPrompt, 2, newAttempts);
```

**With Banana API:**
```typescript
const result = await generateImageFromAPI(userPrompt);
```

### 7. Test the Integration

1. Ensure `.env.local` is configured
2. Restart dev server: `npm run dev`
3. Navigate to http://localhost:3000
4. Enter exhibition
5. When generating images, should now call Banana.dev API
6. Monitor API usage in Banana Dashboard

## API Pricing & Limits

- **Free Tier**: 
  - Limited compute hours
  - Great for development/testing
  - Fair-use policy applies

- **Pro Tier**:
  - Pay-per-use pricing
  - Higher rate limits
  - Priority support

Check Banana.dev pricing page for current rates.

## Troubleshooting

### Error: "API credentials not configured"
- Verify `.env.local` exists in project root
- Check `NEXT_PUBLIC_BANANA_API_KEY` is set
- Restart dev server after updating env vars

### Error: "Model deployment not found"
- Confirm Model Key is correct
- Check model status in Banana Dashboard (should be "Running")
- Ensure model hasn't expired or stopped

### Error: "API request failed"
- Check internet connection
- Verify Banana.dev service status
- Check API quota hasn't been exceeded
- Review Banana Dashboard logs

### Slow Image Generation
- Generation typically takes 30-60 seconds
- Higher quality = longer processing time
- GPU bottleneck may occur during high traffic
- Consider upgrading to better GPU model

## Advanced: Custom Models

To use a custom model with Banana:

1. **Prepare Model**
   - Package as Docker container
   - Include `handler.py` entry point
   - Follow Banana model structure

2. **Deploy**
   ```bash
   banana deploy
   ```

3. **Update API Call**
   - Adjust request payload based on your model
   - Update response parsing in `generateImageFromAPI`

## Alternative: Gemini Vision API

To use Google's Gemini for image analysis instead:

```typescript
const response = await fetch(
  'https://generativelanguage.googleapis.com/v1beta/models/gemini-pro-vision:generateContent',
  {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-goog-api-key': process.env.NEXT_PUBLIC_GEMINI_API_KEY,
    },
    body: JSON.stringify({
      contents: [{
        parts: [{
          text: prompt
        }]
      }]
    })
  }
);
```

## Monitoring & Analytics

Banana.dev Dashboard provides:
- Real-time API usage graphs
- Model performance metrics
- Latency tracking
- Cost analysis
- Error logs

Monitor these regularly to optimize costs and performance.

## Security Best Practices

1. **Never commit credentials**: Keep `.env.local` in `.gitignore`
2. **Use environment variables**: Never hardcode API keys
3. **Rotate keys**: Regularly update API keys
4. **Rate limiting**: Consider adding request throttling
5. **Input validation**: Sanitize user prompts before API calls

## References

- [Banana.dev Documentation](https://docs.banana.dev/)
- [Stable Diffusion Guide](https://docs.banana.dev/guides/model-guides/stable-diffusion)
- [API Reference](https://docs.banana.dev/reference/api-reference)
- [Pricing & Limits](https://www.banana.dev/pricing)

## Support

- Banana.dev Discord: https://discord.gg/banana-dev
- GitHub Issues: Report bugs in project repo
- Banana Support: support@banana.dev
