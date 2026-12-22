# Hedgerow: Essex Wildlife Trust edition

A calm garden wildlife game for iPhone, Android and the web, made for Essex Wildlife Trust. The garden sits on the cliffs above Old Leigh, looking out over the Thames Estuary.

**Demo:** https://peppa-cmd.github.io/Hedgerow-EWT/

This is a private demo for the Trust. The page asks search engines not to list it (`<meta name="robots" content="noindex,nofollow">` in `index.html`). Remove that line when the game goes public.

## How it differs from the family version

- **One garden on each device.** There's no village map, no family village, no shared gardens, gifts or family album, and no village robin or garden show.
- **No fairy.** The fairy, her nights, the fairy door and her notes are gone. The gnome and Mrs Gnome stay.
- **Bird flight replaces Fairy flight.** You fly a robin through your own garden at dawn. Each time your best passes another ten, another bird unlocks: blue tit (10), blackbird (20), goldfinch (30), wren (40), great tit (50), chaffinch (60), bullfinch (70) and long-tailed tit (80). Choose your bird in the row under the game. The flight fills the whole screen (on Android phones and computers the browser's own bars go too). The cross in the corner pauses mid-flight, with a choice of carrying on or going back to the garden, and the bird waits in the air if you switch apps.
- **Nothing is sent anywhere.** The keeper's tools and the problem reports that went to GitHub have been removed. Problems are only written to the browser console.
- **Saves are kept apart.** This edition stores everything under `hedgerow-ewt.` in the browser, so it never mixes with the family version on the same website.

## What's new

- **Title screen**, with the Trust's logo. On the first visit you name your garden and pick Grow a garden or Free play. After that it's one tap back in.
- **About page**, from the title screen or the menu. It has three tabs: the Trust (with links to Two Tree Island, Belfairs, membership and donations), tips to try in your own garden, and the game (copyright, credits and privacy).
- **Sharing.** Photos from the camera, trail camera pictures, certificates, the Christmas card and Bird flight results can be shared to social media through the phone's share sheet. On a computer they're saved as files instead. Every shared picture carries the Trust's logo, small, in a corner.
- **A check for grown-ups.** A simple sum must be answered before a picture is shared or a link leaves the game. Once answered, it isn't asked again for ten minutes.
- **Hedgehogs on Bonfire Night.** The Bonfire Night message now asks players to check bonfires for hedgehogs.
- **Install it like an app.** `manifest.webmanifest` lets Android phones install the game as an app. On iPhone, use Share, then Add to Home Screen.
- **The Trust's birds.** Every bird on the Trust's list of Essex birds that you could see or hear from a garden above Old Leigh is in the game, 78 more in all, each with its own call, picture and description. Three new parts of the journal, each with its own certificate:
  - *More garden birds* (28): visitors to the feeders, lawn and hedge, from crows, jackdaws and rooks to warblers, wagtails, the green woodpecker, the moorhen and, very rarely, a nightingale.
  - *Birds over the garden* (25): birds of prey, gulls, terns, geese, swans, cormorants, the cuckoo and the skylark fly over now and then, and a tap names them. Owls and the woodcock come at dusk, and a little owl sometimes sits on the fence.
  - *Estuary birds* (25): more waders and the little birds of the saltmarsh on the mud at low tide, and ducks and grebes out on the water at any tide. As on the shore, they're named with the magnifying glass.
  None of the game's birds needed removing: every one is on the Trust's list and visits Essex.
- **Contact details.** The About page gives the Trust's address, phone number and contact form, and its charity number.
- **Link preview.** `share.png` is the picture that shows when the link is posted on social media.

## The logo

`ewt-logo.png` is the Trust's logo, on its own white background. The title screen, menu, About page and every shared picture use this one file. On pictures it sits on a small white tab in a corner (top right on trail camera pictures, so it doesn't cover the camera's date and time). `share.png`, the link preview, shows it too: make that again if the logo ever changes.

## Player numbers

The game can count each time it's opened: one anonymous count, with no cookies and nothing stored on the device. It's switched off. To switch it on, set `COUNTER` (next to `BUILD` in `index.html`) to the count address of a privacy-friendly counter, such as GoatCounter's. When `COUNTER` is set, the privacy note on the About page adds a line saying that visits are counted.

## Running smoothly

The garden is drawn on two canvases: the far view (sky, estuary and the Kent shore) on one at the back, and the garden on one in front, so the browser lays them together instead of the game copying the far view in every frame. The game runs at full speed only while you're touching the screen or the view is moving, and at a slower resting pace otherwise.

If frames keep arriving late while it should be running at full speed, the game lowers the resolution it draws at, one step at a time (twice the screen's resolution, then 1.6, 1.3 and 1), and turns off the frosted-glass blur behind the buttons. It remembers the step on that device, and tries one step higher again after three weeks. The setting is kept in the browser's storage on the device, like the garden itself.

## Privacy, in short

There are no accounts, adverts or chat. Gardens are saved only on the device. On Live pace, the game asks Open-Meteo for the current weather in Leigh-on-Sea; nothing about the player goes with that request. Shared pictures go only where the player sends them.

## Releasing

Change `BUILD` in `index.html` with every release (the date and time is fine). Phones compare it with the copy on the website to decide whether to update. A release that keeps the old `BUILD` never reaches phones that already have the game open.

## Copyright

Hedgerow © 2026 Zuton Innovation. All rights reserved. Made for Essex Wildlife Trust. The Essex Wildlife Trust name and logo belong to the Trust.

The journal's handwriting is [Caveat](https://github.com/googlefonts/caveat) by Impallari Type, embedded under the SIL Open Font License (see `LICENSE-Caveat-OFL.txt`). Live weather data comes from [Open-Meteo.com](https://open-meteo.com/) under the Creative Commons Attribution 4.0 licence.
