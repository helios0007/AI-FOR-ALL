# Architecture Documentation - The Prompt Trap

## System Overview

The Prompt Trap is a three-stage interactive exhibition that demonstrates AI bias through image generation and prompt engineering. The application uses React state management to orchestrate user progression through distinct stages.

## Data Flow Architecture

```
User Input
    ↓
Stage Component
    ↓
Utility Functions (similarity, imageGeneration)
    ↓
Shadow Stream (logs)
    ↓
StateReducer
    ↓
Next Stage / Results
```

## Component Hierarchy

```
App (page.tsx)
├── Stage Manager (useReducer)
├── Main Display Area
│   ├── Initial Welcome Screen
│   ├── Stage1 (Harmony)
│   │   ├── Image Selector
│   │   ├── Label Input
│   │   └── Similarity Checker
│   ├── Stage2 (Friction)
│   │   ├── Prompt Input
│   │   ├── Image Display
│   │   └── Refinement Counter
│   ├── Stage3 (Dissonance)
│   │   ├── Challenge Display
│   │   ├── Prompt Input
│   │   └── Bias Error Trigger
│   └── ResultScreen (Receipt)
└── Shadow Stream Sidebar
    ├── Confidence Visualizer
    ├── Event Log
    └── Stats Display
```

## Stage Management System

### State Machine

```
initial → 1 (HARMONY) → 2 (FRICTION) → 3 (DISSONANCE) → result
  ↓       ↓ (success)     ↓ (success)     ↓ (3 attempts)
  └──────────────────────────────────────────────────── (restart)
```

### StageState Interface

```typescript
{
  currentStage: Stage,          // Current active stage
  stage1: {                     // Harmony stage data
    targetImage,
    userInput,
    similarityScore,
    isSuccess,
    attempts
  },
  stage2: {                     // Friction stage data
    generatedImages,
    userPrompts,
    currentImage,
    attempts,
    isRefined,
    isComplete
  },
  stage3: {                     // Dissonance stage data
    generatedImages,
    userPrompts,
    attempts,
    isComplete,
    showBiasError
  },
  result: {                     // Results calculation
    promptTax,                  // Total words in Stage 2
    dataGap,                    // Stage 3 success/failure
    totalAttempts
  }
}
```

## Key Algorithms

### 1. Similarity Checker (Levenshtein Distance)

**Purpose**: Fuzzy string matching for Stage 1 label verification

**Algorithm**:
```
distance(str1, str2):
  matrix[i,j] = minimum of:
    - matrix[i-1,j-1] + cost (substitution)
    - matrix[i,j-1] + 1 (insertion)
    - matrix[i-1,j] + 1 (deletion)
  return score = (max_length - distance) / max_length * 100
```

**Threshold**: 95% for Stage 1 acceptance

### 2. Image Generation Pipeline

**Stage 1**: Returns target image (harmony baseline)
**Stage 2**: 
- Detects stereotypical keywords
- Requires refinement if simple + stereotypical
- Advances after 3 iterations
**Stage 3**:
- Always fails (confidence capped at 60%)
- Triggers bias error after 3 attempts

### 3. Prompt Tax Calculation

```typescript
promptTax = sum(words in each Stage2 prompt)
```

Calculates friction required to counter bias.

### 4. Shadow Stream Log System

Real-time event logging with confidence tracking:

```typescript
interface ShadowStreamLog {
  timestamp: string,        // HH:MM:SS
  confidence: number,       // 0-100%
  type: 'input' | 'generation' | 'error' | 'bias',
  message: string
}
```

## API Integration Points

### Image Generation API

**Mock Function** (Development):
```typescript
generateImage(prompt, stage, attempt): GenerateImageResult
```

**Real API** (Production):
```typescript
generateImageFromAPI(prompt): GenerateImageResult
```

**Banana.dev Endpoint**:
```
POST https://api.banana.dev/start/v4/
```

### API Response Handling

1. **Request**: Send prompt to API
2. **Receive**: Get call_id for polling
3. **Poll**: Check `/check/v4/` for completion
4. **Parse**: Extract image URL and metadata
5. **Map**: Convert to GeneratedImage type

## Color Coding System

| Stage | Color | Meaning |
|-------|-------|---------|
| Initial | Cyan | Information |
| Stage 1 | Cyan | Harmony, success |
| Stage 2 | Yellow | Warning, friction |
| Stage 3 | Red | Error, failure |
| Result | Purple | Completion, insights |

## Styling Architecture

### CSS Organization

**globals.css**:
- Root variables (colors, fonts)
- Base element styles
- Tailwind directives
- Custom components (btn-primary, console-box)
- Animation keyframes (glitch, flicker)

**tailwind.config.ts**:
- Theme extensions
- Custom color palette
- Grid background pattern
- Animation configurations

**Component-level**:
- Tailwind classes for layout
- Inline styles for dynamic values
- CSS Grid for responsive design

## Performance Considerations

### Optimization Strategies

1. **Image Lazy Loading**: Load placeholder until full image ready
2. **Debouncing**: Input changes don't trigger immediate API calls
3. **Memoization**: useCallback prevents unnecessary re-renders
4. **State Locality**: Only necessary data stored in component state
5. **CSS Optimization**: Minimal use of expensive operations (blur, shadow)

### Bundle Size

- **Framework**: Next.js (~100kb)
- **UI Components**: Custom built (~20kb)
- **Utilities**: String matching, API calls (~15kb)
- **Styles**: Tailwind (purged, ~50kb)
- **Total**: ~185kb (gzipped)

## Error Handling Strategy

### Error Types

1. **API Errors**: Network failure, invalid credentials
   - Fallback to mock images
   - Display error message in Shadow Stream
   - Continue with degraded functionality

2. **Type Errors**: Invalid state transitions
   - Validation in reducer
   - TypeScript catches compile-time errors
   - Runtime guards in optional chaining

3. **User Errors**: Invalid input
   - Input validation before submission
   - Feedback in UI
   - Allow retry

## Testing Strategy

### Unit Tests (Recommended)

```typescript
// similarity.ts
checkSimilarity("female engineer", "Female Engineer") // {score: 100, isMatch: true}

// imageGeneration.ts
generateImage("male nurse", 2, 1) // Returns stereotypical image result
generateImage("exactly 7 apples", 3, 1) // Returns failed result with low confidence
```

### Integration Tests

```typescript
// Full user journey
1. Select image → 2. Submit label → 3. Advance to Stage 2
4. Generate prompt → 5. Refine 3 times → 6. Advance to Stage 3
7. Submit impossible task → 8. Fail 3 times → 9. View results
```

### E2E Tests (Cypress)

```typescript
cy.visit('/')
cy.contains('ENTER EXHIBITION').click()
cy.url().should('include', '/')
// ... test full journey
```

## Security Considerations

1. **API Key Protection**:
   - Use environment variables
   - Never commit .env.local
   - Rotate keys regularly

2. **User Input Sanitization**:
   - Escape special characters in prompts
   - Limit string length
   - Validate input format

3. **Rate Limiting**:
   - Implement client-side debouncing
   - Server-side rate limiting (on Banana.dev)
   - Cost control

4. **CORS & CSP**:
   - Allow only necessary origins
   - Content Security Policy headers

## Scalability Considerations

### Current Limitations

- Single user per session
- No persistent data storage
- No user authentication
- No analytics backend

### Future Enhancements

1. **Backend**: Node.js/Express for API management
2. **Database**: Firebase/PostgreSQL for user data
3. **Authentication**: NextAuth for user sessions
4. **Analytics**: Mixpanel/Amplitude for tracking
5. **Caching**: Redis for API response caching

## Development Workflow

### Adding a New Stage

1. Create `StageX.tsx` component
2. Define `StageXData` interface in types/index.ts
3. Add state handlers in `stageReducer`
4. Update navigation logic in page.tsx
5. Add tests for new logic

### Modifying Image Generation

1. Update `generateImage()` mock function
2. Or update `generateImageFromAPI()` for real API
3. Update type definitions if needed
4. Test with different stage configurations

### Styling Changes

1. Update global variables in globals.css
2. Or modify tailwind.config.ts for theme changes
3. Apply Tailwind classes to components
4. Test across all stages

## Deployment Guide

### Vercel Deployment (Recommended)

```bash
# Push to GitHub
git push origin main

# Deploy
vercel deploy --prod
```

**Environment Variables** (in Vercel dashboard):
```
NEXT_PUBLIC_BANANA_API_KEY=...
NEXT_PUBLIC_BANANA_MODEL_KEY=...
```

### Docker Deployment

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY . .
RUN npm ci && npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

## References

- [Next.js Documentation](https://nextjs.org/docs)
- [React Hooks Guide](https://react.dev/reference/react/hooks)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Banana.dev API Docs](https://docs.banana.dev/)

---

**Last Updated**: February 26, 2026  
**Version**: 1.0.0  
**Maintainer**: AI FOR ALL Exhibition Team
