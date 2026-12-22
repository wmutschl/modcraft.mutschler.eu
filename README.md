# modcraft.mutschler.eu

Forwards https://modcraft.mutschler.eu to the modCraft website at
https://modcraft.hippocampus-rockhopper.ts.net. GitHub Pages serves these files because it
provides the HTTPS certificate for the subdomain.

- `index.html` forwards the front page, `404.html` every other path, both with the path kept.
- `privacy.html`, `impressum.html` and `imprint.html` also work without JavaScript.
- DNS: a CNAME record from `modcraft` to `wmutschl.github.io`.

If the website moves, replace the address in all HTML files and in this one.

## Outage check

[`.github/workflows/outage-check.yml`](.github/workflows/outage-check.yml) opens the short
address twice an hour like a visitor, follows it to the website and asks there whether the
model generator is running. If that fails for about five minutes, GitHub e-mails the person
who created the schedule, and the page of the run says what does not work. The check takes the
website's address from `index.html`, so it needs no change if the website moves.

- GitHub sends the e-mail only to someone who watches this repository (*Watch* → *All Activity*
  at the top of its page) and has *Actions* set to *Email* in the
  [notification settings](https://github.com/settings/notifications).
- Test the e-mail: on the
  [page of the check](https://github.com/wmutschl/modcraft.mutschler.eu/actions/workflows/outage-check.yml),
  choose *Run workflow* and tick *Fail on purpose*.
- GitHub switches the schedule off after 60 days without a change in this repository. *Enable
  workflow* on the same page switches it on again; the e-mails then go to whoever did that.
- Before a longer planned downtime, switch it off there with *Disable workflow*.
