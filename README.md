# ML Study Guide

A static study site based on the Machine Learning Study Guide deck. [Open the study guide](https://chadhuvukondi.netlify.app/).

Search the curriculum, open a topic, and mark it complete when you finish. Turn on **Show unfinished topics only** to pick up where you left off. It works alongside the chapter buttons and search. The guide saves progress in your current browser. The house-price regression lab is available whenever you want to see how a prediction changes with house size.

## Run locally

Open `index.html` in a browser. No dependencies or build step are required.

## Publish

In Netlify, import the repository and select the branch you want to publish. Leave the build command empty. The publish directory is configured in `netlify.toml`. For a manual deploy, upload the folder containing `index.html`.

## Files

- `index.html` and `style.css` define the layout and visual design.
- `topics.js` contains the curriculum and definitions.
- `app.js` handles search, filters, progress and the regression lab.


