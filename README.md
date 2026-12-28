# Cat Chef Post Generator

Drafts YouTube Shorts titles and descriptions from a CSV of recipes, using the Gemini API.

## Features
- Structured JSON output
- Checks title length and repeated openings, with retries
- Handles busy-server errors
- Skips recipes already written
- Small web app (Gradio) for making a post from any recipe

## How to run
1. Open the notebook in Google Colab.
2. Add a Colab secret named GEMINI_API_KEY.
3. Choose Runtime, then Run all.

## Example output
Tiny Cat Chef Makes Egg Fried Rice

Little paws toss chilled white rice, egg, oil, green onion, soy sauce, salt, and MSG into a sizzling mini wok. This adorable feline master cooks up the ultimate comfort dish in seconds!

Ingredients:
- chilled white rice
- egg
- oil
- green onion
- soy sauce
- salt
- MSG

#EggFriedRice #CatChef #Shorts

<img width="1298" height="577" alt="image" src="https://github.com/user-attachments/assets/5e1f648c-52c4-48cb-96a7-2b9083758ac6" />
