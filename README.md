# AI Career Copilot
Resume analysis using Gemini, a static HTML UI and a Vercel serverless API.

## Deploy
Import this project into Vercel from a GitHub repository. Add `GEMINI_API_KEY` and `GEMINI_MODEL` environment variables in Vercel before deploying. Set the model to the exact model ID available in your Google AI Studio account. Never commit the key. Test the deployed page with anonymized resume text. This starter has no user authentication or application-level rate limiting; configure rate limits and usage controls before public use.

## Evaluation
Colab tests: one original resume and four synthetic resumes. Scores: 60, 50, 60, 75, 75; mean 64. These are model outputs, not validated hiring decisions. Five real resumes remain a task requirement.
