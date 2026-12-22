# modcraft.mutschler.eu

Forwards https://modcraft.mutschler.eu to the modCraft website at
https://modcraft.hippocampus-rockhopper.ts.net. GitHub Pages serves these files because it
provides the HTTPS certificate for the subdomain.

- `index.html` forwards the front page, `404.html` every other path, both with the path kept.
- `privacy.html`, `impressum.html` and `imprint.html` also work without JavaScript.
- DNS: a CNAME record from `modcraft` to `wmutschl.github.io`.

If the website moves, replace the address in all HTML files and in this one.
