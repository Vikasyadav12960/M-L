# ML Study Guide

A static study site based on the Machine Learning Study Guide deck. [Open the study guide](https://chadhuvukondi.netlify.app/).

## What you can do today

- Search the curriculum by topic or term, or use the chapter buttons to narrow the list.
- Open a topic and mark it complete. Turn on **Show unfinished topics only** to pick up where you left off, even while using search or a chapter filter. Your progress is saved in the current browser.
- Try the house-price regression lab. Move the size slider and compare predictions inside and outside the training range.

Completion is stored per browser and site address. Clearing site data resets it. If browser storage is unavailable, you can still mark topics during the current session.

## Run locally

Open `index.html` in a browser. No dependencies or build step are required.

## Publish

In Netlify, import the repository and select the branch you want to publish. Leave the build command empty. The publish directory is configured in `netlify.toml`. For a manual deploy, upload the folder containing `index.html`.

## Files

- `index.html` and `style.css` define the layout and visual design.
- `topics.js` contains the curriculum and definitions.
- `app.js` handles search, filters, progress and the regression lab.

## Contributing

Keep each commit focused on one logical change. Include the tests and documentation that explain that change in the same commit.
