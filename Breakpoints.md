**1** ✦ **Smallest mode** (e.g. 160 x 120) is activated when the iFrame is < 260 px wide. It's an static image that shows title + play + backimage - and is itself a direct link to fullscreen.
**2** ✦ **Micro mode** (e.g. 260 x 190) is activated when the iFrame is > 260 px wide. It's an static image that shows title + play + backimage + **duration + price** - and is itself a direct link to fullscreen.
**3** ✦ **Tiny mode** (e.g. 340 x 190) is activated when the iframe is > 340 px wide. It's the "minimum playable version". It shows title + play + backimage + duration + views + ratings + link to fullscreen (+ price, if there is + further screens for login + PPV confirmation) + **the video.**
**4** ✦ **Mini mode** (e.g. 490X280) is activated when the iframe is > 490 px wide. It shows title + play + backimage + duration + views + ratings + link to fullscreen (+ price, if there is) + login + "share" (and copy link to clipboard) + "watch later" + the video + **menu and associated screens.**
**5** ✦ **Mobile Horizontal Fullscreen Mode** (depends on the size of your mobile screen) is activated when the user taps the fullscreen button and holds the device in horizontal position. It has all the features of the _Mini Mode_.
**6** ✦ **Mobile Vertical Fullscreen Mode** (depends on the size of your mobile screen) is activated when the user tap the fullscreen button and holds the device in vertical position. It shows all the features of the _Mini Mode / Mobile Horizontal Fullscreen Mode_, but optimized for vertical [Like in here (rough)](https://github.com/Paratii-Video/paratii-player/files/1308194/FULL_MOBILE_VERT.pdf).
**7** ✦ **Large mode** (e.g. 1920 x 1080). A fullscreen standalone version **_(there must have an activation threshold here, right?_**).

For now, we've produced a proposal for Tiny. It's undergoing some changes still (like lack of volume control in screen 10). See the image below:

**[TINY.pdf](https://github.com/Paratii-Video/paratii-player/files/1308170/TINY.pdf)**

**For the MVP we think we need tiny mode + mini mode + smallest** (this last one is minimal and static). _Mobile Vertical Fullscreen, Mobile Horizontal Fullscreen, Micro_ and _Large_ modes can come afterwards. _Tiny_ will most likely appear in mobile, where its fullscreen link will bring to _Mini_, which will also be nice on desktops, but won't have a link for "further fullscreen" (on desktop) yet. So we'll implement the front-end for these (_Tiny + Mini_), beginning w/ the pay-per-view flow.

To have an idea for the _Mobile Horizontal Fullscreen Mode_, similar to the _Mini Mode_ (very rough still), see this WIP: [flow mobile_HORIZONTAL.pdf](https://github.com/Paratii-Video/paratii-player/files/1308195/flow.mobile_HORIZONTAL.pdf)
