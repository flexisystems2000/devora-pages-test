# JAMB Questions Server — AI Integration Working Copy

This repository contains a separate working copy of the `index.js` server from `wizzyboy2008/jamb-questions-server`.

## What changed in this phase

- Preserves the existing question retrieval, StarHub source handling, passages, cloze handling, image normalization, diagnostics, and existing API routes.
- AI solves from the question, options, passage, instruction, and subject only. Candidate answers and database answer keys are not sent to the AI prompt.
- Compares the independent AI answer with the database answer only after the AI response is produced.
- Returns structured `reviewPayload` metadata for answer mismatches, low confidence, AI uncertainty, unavailable AI responses, and image questions.
- Image questions are marked pending review because the current AI model call is text-only; the server does not claim that the image was interpreted.
- Keeps request-specific review information out of the AI solution cache.

## Review queue integration status

The server returns `reviewPayload` to the caller. It does **not** write directly to Firebase Realtime Database yet because this server copy does not contain a configured Firebase Admin credential. The next integration step is for the exam frontend/server flow to submit pending payloads to the existing `aiQuestionReviews` queue.

## Configuration

Existing environment variables remain in use. Optional confidence threshold:

```env
AI_REVIEW_CONFIDENCE_THRESHOLD=0.75
```

## Safety

This is a working copy only. It has not been deployed to Render and does not change the original repository's `main` branch.
