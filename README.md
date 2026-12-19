# Formula Vee Setup Predictor

A setup predictor web page for our Formula Vee race car. It is the stretch goal of the MECH-446 Advanced Vehicle Dynamics project at Kettering University (Ethan Satterley and Ryan Eichner, Fall 2026).

## What it does

- You enter the setup, tire info, conditions and a handling complaint or goal.
- Everything updates live. A prediction panel (top on a phone, right side on a laptop) moves as you change any setting, and each group of settings shows its own effect.
- The page has four tabs: Setup, Handling (top 3 changes), Session (details and save) and Log.
- It predicts two model outputs for that setup:
  - Stability limit [g]: the lateral acceleration where steady cornering turns unstable. Higher is better.
  - K at 0.5 g [deg/g]: understeer gradient. Higher means more push.
- It ranks the top 3 one-step setup changes for the complaint, with a confidence label and a short reason.
- It keeps a session log, and it has a "Model data" page where every number can be edited.

## How to open it

- Double-click `index.html`. No server, no build step, no internet needed.
- Or host the folder on GitHub Pages and open the link. Then it also works offline and can be added to a phone home screen.

## Files

- `index.html`: the whole page (HTML, CSS and JavaScript).
- `manifest.json` and `sw.js`: offline use and "add to home screen". The page works without them.
- `icon-192.png` and `icon-512.png`: the home screen icon.

## Using it at the track

- Open the GitHub Pages link once with a signal. After that the page works with no signal.
- The log is kept per device. Use "Share or save log" to send it to another device, then "Import JSON" there.
- "Same as last session" and the + and - buttons make entry quick.

## Where the numbers come from

- All numbers are from the project's MATLAB/Simulink sweeps (Stage 3 model, swing axle rear, steady cornering at 30 m/s).
- Baseline car: rear spring 150 lb/in, rear camber -3 deg, front camber -2 deg, zero toe, no ballast, no front sway bar. Baseline results are 0.723 g, K 3.03 deg/g and 1.20 in rear rise at 0.8 g.
- Camber, toe, ballast and spring effects add up almost exactly in the model (within 0.001 g and 0.003 deg/g), so the page adds the effects together.
- A sway bar does not add up with the other changes. The page still uses the sum and shows a warning.
- Ballast effects are scaled by mass from the 20 lb table. That scaling is an approximation.

## Limits

- Tire data is estimated and peak grip is a placeholder.
- Camber never costs grip in the tire model, so camber gains are an upper bound.
- Braking, throttle, tire pressure and tire wear are not in the model.
- The model is not validated against the real car yet.

## Changing the model data

- Press "Model data" at the top of the page.
- Edit any table, the baseline values, the input ranges and step sizes, or the scoring weights.
- You can paste a block of numbers from MATLAB or a spreadsheet into a grid. Click the top left cell you want to fill, then paste.
- "Save" keeps the edits on this device (localStorage). "Reset to built-in values" removes them.
- "Export data JSON" and "Import data JSON" move the data between devices.
- The footer shows "Data: built-in (Dec 19, 2026)" or "Data: edited on (date)".

## Self-test

- Open the page, open the browser console and type `runTests()`.
- It checks the baseline, the combined setups A to D, clamping, interpolation and the recommendation rules, using the built-in data.
