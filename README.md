# Cardmarket to Mythic Tools

A small, browser-based converter for Cardmarket collection CSV exports.

## GitHub Pages

The site is deployed automatically from the `main` branch by the GitHub Actions workflow. After the first deployment, it will be available at:

https://thomas-bombrun.github.io/cm-to-mt/

In the repository settings, ensure **Pages → Build and deployment → Source** is set to **GitHub Actions**.

## Use

Open [index.html](./index.html) in a browser, choose or paste the Cardmarket CSV, then select **Convert collection**. The resulting text can be copied or downloaded as a `.txt` file. Output lines use this format:

```text
1 Lightning Bolt (LEA) 161
```

Cardmarket product IDs are resolved using the public Scryfall API, so conversion requires an internet connection. Cardmarket condition, language, and foil flags are not represented in this output format. No CSV data is uploaded to this project or stored by the page.