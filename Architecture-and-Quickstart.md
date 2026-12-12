# Interactive Portfolio Hub & MotionBanner Studio Wiki — Architecture & Quickstart

## Site & Banner Pipeline

1. `scripts/build_site.py` queries live GitHub repository metadata, releases, and showcase media to generate `index.html`, per-repo `/projects/<repo>/` landing pages, `sitemap.xml`, and `llms.txt`.
2. `scripts/motion_banner_studio.py` renders deterministic 24-bit looping Animated WebP banners (`1200×320`, 18 fps) with theme-matched animated glowing perimeter borders.
3. `scripts/submit_indexnow.py` broadcasts updated URLs to IndexNow endpoints after deployment.

