# Showcase maintenance

This is a documentation-only mirror. The desktop app's development folder stays the source of truth. The showcase has no analytics, runtime API calls or externally loaded fonts/images. Do not commit the app's working tree or private settings.

- **Name change:** edit the display name in README, site title and banner labels after confirming what was renamed. Keep the neutral repository slug and archive historic release names accurately. Do not assume a cosmetic rename changes the executable or data path.
- **Behavior change:** confirm it in the latest trusted source or build. Update the relevant part of the guide and add a concise change note. Refresh only screenshots affected by the change.
- **Release:** use the [release checklist](releases.md). Documentation changes do not create a tag, attach artifacts or publish a release.
- **Screenshots:** use app-only captures with fictional examples. In review, inspect every replacement for credentials, usernames, file paths, and private chat. Do not upload `.env`, keys, build logs, unreviewed images, or live app-data folders.
- **Private review:** leave GitHub Pages off unless private site access has been explicitly verified. A private repo does not guarantee private Pages hosting. Preview the static site locally by opening `index.html`.

Recurring maintenance starts only after the owner approves the first pass. On future review runs, check the canonical source and release state, edit only private docs for verified changes, and stop/ask before changing visibility or release state. If the source was moved or unavailable, don't infer changes from an old snapshot.
