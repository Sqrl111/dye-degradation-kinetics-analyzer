# Dye Degradation Kinetics Analyzer

A lightweight, zero-dependency, browser-based web application for analyzing photocatalytic and catalytic dye degradation experiments from UV–Vis absorbance (O.D.) readings.

## Features

- **Automatic C₀ derivation:** Reads the initial absorbance (`C₀`) directly from the `0 min` entry—no separate manual input field required.
- **Kinetic metrics:** Computes `Cₜ / C₀`, `% Degradation`, and `ln(C₀ / Cₜ)` automatically for each time point.
- **Pseudo-first-order fitting:** Calculates the apparent rate constant `k` (min⁻¹), coefficient of determination (`R²`), and half-life (`t₁/₂`).
- **Built-in visualizations:** Renders `Cₜ / C₀` line plot, `% Degradation` bar chart, and `ln(C₀ / Cₜ)` linear regression fit using HTML5 Canvas.
- **Export options:** Export calculated tables as CSV or save/print publication-friendly reports to PDF via your browser.

## Getting Started

No installation, build step, or server is required.

1. Download or clone this repository.
2. Open `index.html` in any modern web browser.
3. Replace the sample data rows with your experimental time (min) and absorbance (O.D.) readings, ensuring a `0 min` row is included.
4. Click **Analyze & Plot**, then export to CSV or **Print / Save PDF**.

## Roadmap

- Support second-order (`1/Cₜ`) and zero-order kinetics model comparisons
- Add automated unit tests for calculation and regression logic
- Add multi-sample dataset overlay and CSV import
- Validate cross-browser PDF print layout edge cases

## Contributing

Contributions, bug reports, and feature requests are welcome via GitHub Issues and Pull Requests.

## License

This project is released under the [MIT License](LICENSE).
