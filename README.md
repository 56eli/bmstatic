# bmstatic

A single static page of bookmarks, sized for thumbs.

**Live:** https://56eli.github.io/bmstatic/

No build step, no dependencies. `index.html`, one manifest, two icons.

## Add or remove a link

Edit `index.html`. Every link is one block:

```html
<a href="https://example.com/">
  <span class="badge" style="background:#58a6ff">E</span>
  <span class="txt"><span class="name">Example</span><span class="host">example.com</span></span>
</a>
```

Copy a block, change the four values (href, badge letter, badge colour, name, host),
put it under the section heading you want, and push to `main`. Pages redeploys in
about a minute.

Badge colours in use: `#d97757` (Claude), `#58a6ff` (coding tools), `#3fb950`
(game dev), `#a371f7` (models), `#f0883e` (hardware).

## On the phone

Open the live URL, then the browser menu → **Add to Home screen**. It installs as
"Links" and opens standalone, without the address bar, using `manifest.webmanifest`.
