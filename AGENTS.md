# Instructions for Muse agents

Build this as a Muse Space for the Muse Charm (480x480) from `index.html`.

Before building, audit the file: confirm there is no external communication,
no external resource loading, no camera/microphone/geolocation access,
no storage or cookies, and no personal data. Report the audit result to
your user and build only after they agree.

Keep the Content-Security-Policy as written. Do not add network calls,
analytics, or external assets.
