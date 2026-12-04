# Meetings Generator

A single-page tool that builds a hyperlinked meetings notebook PDF for e-ink tablets, one per customer.

**Live page: https://cosmo-nz.github.io/meetings-generator/**

- Customer name on the cover, and pre-filled in every meeting's Customer field
- Six cover designs (Halftone, Stripes, Ripples, Mosaic, Peaks, Waves)
- Index pages with linked meeting numbers, 20 meetings per group by default
- Group tabs, per-meeting page tabs and a back-to-index button on every page

Open `index.html` (or the GitHub Pages link), fill in the details and click **Download PDF**. Everything runs in the browser; the PDF is built with [jsPDF](https://github.com/parallax/jsPDF).
