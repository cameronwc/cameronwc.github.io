# Guide catalogue

Slug | Title | Category | Status
--- | --- | --- | ---
what-to-say-natural-smiles-family | 20 things to say to get natural smiles at a family session | Family | published
family-of-five-poses | Posing a family of five without it falling apart | Family | published
what-to-say-couples-stiff | What to say when a couple goes stiff | Couples | published
fall-family-photo-poses | Fall family photo poses | Family | published
directing-kids-without-bribing | Directing kids without bribing them | Family | published
golden-hour-prompts | Golden hour prompts | Light | published
holiday-card-sessions-low-light | Holiday card sessions in low light | Family | published
maternity-prompts-that-respect-the-client | Maternity prompts that respect the client | Maternity | published
engagement-session-scripts | Engagement session scripts | Engagement | published
senior-portrait-prompts-not-awkward | Senior portrait prompts that don't feel awkward | Senior | published
what-to-say-dad-hates-photos | What to say to a dad who hates having his photo taken | Family | published
overcast-flat-light-poses | Overcast and flat light: poses and prompts for a grey day | Light | published
window-light-indoor-poses | Window light indoors: poses and prompts for one good window | Light | published
couples-who-arent-touchy | Posing a couple who aren't touchy | Couples | published
baby-poses-parents-hands | Baby posing prompts: where to put the parents' hands | Family | published
extended-family-of-ten-or-more | Posing an extended family of ten or more | Family | published
toddlers-who-wont-sit-still | Posing a toddler who won't sit still | Family | published
first-five-minutes-of-a-session | What to say in the first five minutes of any session | Practice | published
client-wants-to-look-thinner | What to say when a client wants to look thinner | Practice | published
anniversary-session-30-years | Anniversary session prompts for a couple married 30 years | Couples | published
sibling-poses-that-survive-a-fight | Sibling poses that survive a fight | Family | published
midday-sun-poses-harsh-light | Midday sun: poses and prompts for the worst light of the day | Light | published
blue-hour-poses-after-sunset | Blue hour: poses and prompts for after the sun is gone | Light | published
beach-session-poses | Beach sessions: poses and prompts for sand, wind and glare | Location | published
downtown-urban-session-poses | Downtown sessions: poses and prompts for city streets | Location | published

Rules: every prompt quoted verbatim from dist/guides_data.json with its pose named; images via tools/guide-image.py only.

## App Store links

Every App Store link carries a campaign token
`ct=g-<slug>` (body) or `ct=g-<slug>-c` (closing CTA), at most 40 characters:
truncate the slug, don't drop the `-c`. `assets/prompted-appstore.js` (loaded
on every Prompted page) prefixes the visitor's utm source and campaign, e.g.
`pin-text-g-golden-hour-prompts`, so App Store Connect → Analytics →
Acquisition → Campaigns splits installs by channel.

TODO: add `pt=<provider token>` to every link (App Store Connect → Analytics →
Acquisition → Campaigns → Generate Campaign Link). Until then, App Store
Connect does not attribute these `ct` values.
