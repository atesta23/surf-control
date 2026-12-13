# surf-control

Phone control page for the private `surf-check` repo: daily report on/off,
"send now" buttons, and the latest report. A static page on GitHub Pages; it
holds no data or secrets. It talks to GitHub with a fine-grained token that you
paste into the page, which keeps it only in that browser's local storage.

Token: github.com → Settings → Developer settings → Personal access tokens →
Fine-grained tokens → Generate. Repository access: only `atesta23/surf-check`.
Permissions: Actions (read and write), Variables (read and write), Contents (read).

deploy
