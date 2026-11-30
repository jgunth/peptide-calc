# Peptide Calc 💉

**Repo description:** A mobile dose calculator that converts vial strength and mixing volume into insulin-syringe units, with vial tracking and a dose log.

**Live app:** https://jgunth.github.io/peptide-calc/peptide_pwa.html

## Why I built it

Working out a dose means converting between three units: milligrams in the vial, milliliters of water used to mix it, and the unit markings on an insulin syringe. Doing that math by hand every time is slow and easy to get wrong. I wanted something that does it instantly on my phone.

## What it does

- **Calculate:** enter the vial size (mg) and water added (mL), then slide to the syringe units. It shows the dose right away.
- **My Vials:** save active vials and track how much is left in each as doses are logged. Finished vials can be retired with one tap.
- **History:** a timestamped log of every dose, which stays even after a vial is retired
- Installs to the home screen and works offline. Everything stays on the device, with no account or sign-in.

## How it's built

- **Front end:** a single HTML/CSS/JavaScript file set up as a Progressive Web App (PWA)
- **Data:** the browser's local storage, on the device only
- **Hosting:** GitHub Pages
- **Built with:** Claude (Anthropic) as my AI pair-builder. I came up with the idea and the feature set, and I tested and deployed it myself.

## Next

I'm considering a Google Sheets sync or an n8n webhook so the dose log can be backed up and fed into other workflows.

> ⚠️ This is a math tool, not medical advice. Check every dose with a qualified professional.
