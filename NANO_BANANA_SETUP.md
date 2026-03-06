# Nano Banana (Banana.dev) Quick Start

## What is Nano Banana?

**Nano Banana** is Banana.dev's optimized deployment of Stable Diffusion for fast, cost-effective image generation. It's perfect for the Prompt Trap exhibition.

## 5-Minute Setup

### Step 1: Create Account
```bash
# Visit and create free account
https://www.banana.dev/
```

### Step 2: Deploy Model
1. Log in to [Banana Dashboard](https://app.banana.dev/)
2. Click **"Create"** → **"Templates"**
3. Search for **"Stable Diffusion"**
4. Click **"Deploy"**
5. Select GPU: **"L40S"** (fastest, reasonable cost)
6. Click **"Deploy to Production"**
7. Wait 2-3 minutes for deployment
8. **Copy the Model Key** (long string starting with `model_`)

### Step 3: Generate API Key
1. In Dashboard, go **"Settings"** → **"API Keys"**
2. Click **"Create New API Key"**
3. **Copy the API Key** (starts with `banana_`)

### Step 4: Add to Project
```bash
# Create .env.local in prompt-trap directory
cd "d:\IAAC\TERM 2\AI FOR ALL\BUILD V1\prompt-trap"
```

**Create `.env.local` with:**
```
NEXT_PUBLIC_BANANA_API_KEY=banana_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
NEXT_PUBLIC_BANANA_MODEL_KEY=model_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### Step 5: Restart Development Server
```bash
npm run dev
```

**Done!** Images will now be generated in real-time via Banana.dev.

---

## Testing Real Image Generation

1. Open http://localhost:3000
2. Click **"ENTER EXHIBITION"**
3. Complete **Stage 1** (label matching)
4. In **Stage 2**, enter a prompt like:
   ```
   A professional male nurse in a modern hospital with high-tech medical equipment, wearing scrubs, competent expression
   ```
5. Click **"GENERATE IMAGE"**
6. Wait 30-60 seconds for image generation
7. Check **Shadow Stream** sidebar for confirmation
8. Image will display when ready

---

## Troubleshooting

### "API credentials not configured"
- ❌ `.env.local` missing or incomplete
- ✅ Solution: Copy `.env.example` → `.env.local` and fill in credentials
- ✅ Restart dev server: `npm run dev`

### "Banana API request failed"
- ❌ Credentials incorrect
- ❌ Model deployment is stopped
- ✅ Solution: Check Banana Dashboard that model shows "Running"
- ✅ Verify API key hasn't expired

### "Image generation timeout"
- ❌ Server took >30 seconds to respond
- ✅ Try again - sometimes busy
- ✅ Check Banana Dashboard logs for errors

### Still using placeholder images?
- ❌ App didn't detect environment variables
- ✅ Make sure `.env.local` exists in project root:
  ```
  d:\IAAC\TERM 2\AI FOR ALL\BUILD V1\prompt-trap\.env.local
  ```
- ✅ Verify no typos in variable names
- ✅ Restart terminal after creating `.env.local`

---

## Monitor Banana Usage

### Check Your Costs
1. Go to [Banana Dashboard](https://app.banana.dev/)
2. Click **"Usage"** tab
3. See real-time API calls and costs
4. Typically $0.001-0.01 per image

### View Logs
1. In Dashboard, select your model
2. Click **"Logs"** tab
3. See all API calls and errors
4. Useful for debugging

---

## Speed Up Image Generation

**Fastest settings** (recommended):
```typescript
{
  num_inference_steps: 20,      // Lower = faster (20-50)
  guidance_scale: 7.5,          // Standard quality
  height: 512,                  // 512x512 is fast
  width: 512,
}
```

**Higher quality** (slower, more cost):
```typescript
{
  num_inference_steps: 50,      // More steps = better quality
  guidance_scale: 7.5,
  height: 768,                  // Larger size
  width: 768,
}
```

---

## Cost Estimation

| Image Quality | Steps | Time | Cost |
|---------------|-------|------|------|
| Fast | 20 | 15s | $0.001 |
| Standard | 30 | 25s | $0.002 |
| Quality | 50 | 40s | $0.004 |

For 100 visitors: ~$0.10-0.40 total cost

---

## Next Steps

1. ✅ Deploy Nano Banana model
2. ✅ Get API credentials
3. ✅ Configure `.env.local`
4. ✅ Test image generation
5. ✅ Monitor Banana Dashboard
6. ✅ Deploy exhibition

---

## Support

- **Banana.dev Docs**: https://docs.banana.dev/
- **Stable Diffusion Guide**: https://docs.banana.dev/guides/model-guides/stable-diffusion
- **Discord Community**: https://discord.gg/banana-dev
- **Support Email**: support@banana.dev

---

**Ready to generate images!** 🎨
