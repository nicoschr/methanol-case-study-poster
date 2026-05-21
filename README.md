# Methanol Case Study Poster Links

Small static landing page for the poster QR code.

Recommended public URL:

```text
https://nicoschr.github.io/methanol-case-study-poster/
```

The QR code should point to this landing page, not directly to the SENSE
repository. That keeps the SENSE repository separate and lets the landing page
link to the SENSE code, Nicolas Schroeder's profile, and SUPERLab.

## Publish

Create a separate public GitHub repository named:

```text
methanol-case-study-poster
```

Copy `index.html` to the repository root and enable GitHub Pages from the main
branch. The final page should then be available at the recommended URL above.

If you choose a different URL, regenerate the QR code:

```bash
conda run -n dump python poster_links/make_qr.py "https://your-final-url.example/"
```

