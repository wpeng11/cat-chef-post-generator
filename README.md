# Cat Chef Post Generator

Drafts YouTube Shorts titles and descriptions from a CSV of recipes, using the Gemini API.

## Features
- Structured JSON output
- Checks title length and repeated openings, with retries
- Handles busy-server errors
- Skips recipes already written

## How to run
1. Open the notebook in Google Colab.
2. Add a Colab secret named GEMINI_API_KEY.
3. Choose Runtime, then Run all.
