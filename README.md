# Gemini clone

A chat page in the style of Google Gemini that sends questions to the Gemini API and shows the answers.

## What is inside

- `src/components`: sidebar and main chat view
- `src/context/Context.jsx`: shared state
- `src/config/gemini.js`: connection to the Gemini API

## Run it

Needs Node.js.

```
npm install
npm start
```

Then open http://localhost:3000.

To get answers, put your own Gemini API key in `src/config/gemini.js` and do not commit it. The model
named there is an old one and may need changing to a current one.

**Built with:** React, Context API, Google Generative AI library
