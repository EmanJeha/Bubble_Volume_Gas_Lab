BUBBLE VOLUME GAS LAB – MIS Grade 11 · ICT Integrated Project 2 (computer vision)

What it does
- The camera watches an upside-down graduated cylinder in a water tray. Air from a needle-free syringe pushes water out.
- The page finds the water boundary by edge detection inside a box you place (you can correct it by hand).
- Calibration: click two or more graduation lines and type their values; the page fits a straight line (least squares)
  and shows each mark's residual.
- Record the syringe volume each time: the page compares camera and syringe volumes (residuals, bias, RMSE,
  best-fit slope, R²) with two graphs. Export CSV.

How to use
1. Choose the live camera, a video / photo (for example recorded on a phone), or the Demo.
2. Calibrate: press "Calibrate", type a mark value, click that graduation line. Repeat (3 marks is best).
3. Place the blue box over the water boundary, away from the printed numbers.
4. With no air added press "Set zero". Inject air in steps (for example 5 mL), type the syringe total, press "Record".
Demo: "Auto-calibrate demo", "Set zero", then "Inject 5 mL" and "Record".

Needs: Chrome or Edge, opened from the https link (GitHub Pages) for the live camera. Works offline once loaded.
Safety: needle-free syringe only; keep water away from the laptop. The picture is not recorded or uploaded.

Files
index.html             the website (upload to GitHub)
sample_bubble_log.csv  demonstration data for "Sample data"
setup.jpg              set-up diagram
