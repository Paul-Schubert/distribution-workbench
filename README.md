# Distribution Workbench

An interactive statistics tool that runs entirely in your browser. Start from the standard normal and change one thing at a time to see how centre, spread, shape and tail areas respond.

**Try it:** _(add the GitHub Pages link here once Pages is turned on)_

## What it does

- Explore 10 distributions: Normal, Skew-normal, Student's t, Log-normal, Exponential, Gamma, Beta, Uniform, Binomial and Poisson
- Shade σ bands, show mean/median/mode markers, and compare against a reference normal
- Drag handles on the plot to measure tail and interval probabilities
- Draw random samples and compare the histogram with the theory
- Run one-sample, two-sample and paired t-tests and z-tests
- Plan studies with power and sample-size calculations
- Measure overlap between two groups and test equivalence (TOST)

See [changelog.html](changelog.html) for what each version added.

## How it's built

A single HTML file with no libraries: plots are drawn on an HTML canvas, and all the statistics are computed in plain JavaScript. Built with help from Claude.

## Found a problem?

Please [open an issue](../../issues) describing what you did and what looked wrong.
