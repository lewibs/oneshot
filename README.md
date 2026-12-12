# OneShot

![OneShot](meta/oneshot.png)

A minimal Android browser for looking things up without getting pulled in. You open it, search or paste a link, get what you came for, and leave: the full utility of the internet with nothing to scroll.

## How it works

- **Home screen:** a search box and your last five searches, each with an X to delete it. Nothing else.
- **Pages look normal:** Google and every other site are shown as they are, with their own headers and styles.
- **Top bar:** shows the page's full address, kept current as you move around a site. Tap it to select the address and copy it, or type over it to search. The logo repeats your last search; the X clears the box. The bar slides away as you scroll down and back as you scroll up.
- **Back:** from a site, Back returns to the Google results; from the results, it returns to the OneShot home screen. From Google's AI Mode chat, Back returns to the results it was opened from.
- **Default browser:** OneShot can be set as Android's default browser, and also handles shared text and web searches from other apps.

## What's blocked

**Shorts and Reels** never open: YouTube Shorts, Instagram Reels and Facebook Reels, whether from a link, a search result or inside the site.

**Social sites** are locked to the page you opened:

YouTube, Reddit, Instagram, TikTok, Facebook, X/Twitter, Threads, Pinterest, LinkedIn, Tumblr, 9GAG, Imgur, Quora, Twitch, Bluesky

- Links within the site are blocked; links off it still work.
- Scrolling is capped at three screens.
- Links never escape into the YouTube or Reddit apps.

**Infinite scroll anywhere else:** a page that loads more content twice as you near its bottom counts as a feed, and its scrolling is capped from then on.

**Always allowed:** sign-in, consent and payment pages (Google, Apple, Microsoft, PayPal, Stripe and others), so logins and checkouts don't break.

Every other site works normally, including links to anywhere.

Site lists and limits live in `app/src/main/java/dev/oneshot/app/Policy.kt`.

## What it doesn't stop

OneShot only controls itself. Other browsers and apps on the phone still work, so it helps most when it's the only way online: uninstall or disable other browsers and the social media apps. Sites outside the social list with endless content (news, forums, video sites) are only capped once they're detected as infinite scroll.

## Build

`./gradlew installDebug`
