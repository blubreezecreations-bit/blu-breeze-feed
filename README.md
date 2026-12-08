# Blu Breeze Pinterest feed

Rebuilds an RSS 2.0 copy of https://blubreezecreations.com/blogs/blog.atom every 3 hours and publishes it with GitHub Pages at `/feed.xml` for Pinterest auto-publish. No secrets.

## 2:3 pins

If `media/pins/<article-handle>.jpg` exists, the feed uses it as the post's image instead of the 4:3 featured image, so Pinterest auto-publish pins the tall 1000×1500 version. Build it with `blu-breeze-studio/blog-covers` (`<slug>-pin.jpg`) and copy it here **before the post goes live**: Pinterest pins each post once, from whatever image the feed shows at that moment. Posts without a pin file keep their featured image.
