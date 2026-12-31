# Fingertip Caddie
A mobile-first, GPS-powered golf companion for Elma Meadows Golf Course. It combines a browser-rendered 3D digital twin, terrain-aware club recommendations, GPS shot tracking, strategic decisions and local golfer profiles.

## Candidate 9
- 18-hole terrain model and flyover.
- Personalized distance, terrain, hazard and wind-aware recommendations.
- Conservative, balanced and aggressive options when model evidence supports them.
- GPS journals, penalty/relief handling, scorekeeping and reports.
- Golfer history stored locally; simulated walks are separate from genuine performance.

Automated regression tests passed across all 18 holes. Physical scenery registration, bunker geometry and iPhone validation remain ongoing. Mapped clearance is not a guarantee of real-world clearance.

## Deployment
The two archive parts contain only public static web assets, including the JavaScript application source and terrain data. No private golfer journals, photos, credentials or reports are bundled.

Render Static Site:
- Branch: main
- Build command: `cat candidate9.tar.gz.part-01 candidate9.tar.gz.part-02 | tar -xz`
- Publish directory: `dist`

No server or paid AI API is required.
