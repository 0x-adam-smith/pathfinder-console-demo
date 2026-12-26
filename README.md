# Pathfinder console demo

A demo of a founder's daily operating console. **The company and everything about it is made up**:
Brambleworks, every person, company and figure, and the headlines in the News section. The only real things are
the public perp prices in the strip under the header, the OSINT watch section (public headlines, military flight
counts from adsb.lol, Polymarket odds and one public X post: a snapshot from when the page was built, labelled
as real with its sources and times) and the TBPN video.

- `index.html` is the whole site: one file, no outside scripts or fonts, no analytics.
- Nothing loads from YouTube until the TBPN panel is opened.
- What a visitor changes is kept in their own browser and nowhere else.

The page is built by a private repository and copied here. Do not edit it by hand: it is replaced on each build.

## Turning the site on

Settings, Pages, "Deploy from a branch", branch `main`, folder `/ (root)`, Save. The address appears on that
page a minute or two later.
