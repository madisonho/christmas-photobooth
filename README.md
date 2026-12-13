<div align="center">

# Christmas Photobooth

A browser photo booth for the vintage black-and-white "Last Christmas" photo booth trend.

[![MIT](https://img.shields.io/badge/license-MIT-191919?style=flat-square)](LICENSE)
[![html: no build step](https://img.shields.io/badge/html-no%20build%20step-191919?style=flat-square)](index.html)
[![Live site](https://img.shields.io/badge/live-christmas--photobooth--lemon.vercel.app-191919?style=flat-square&logo=vercel&logoColor=white)](https://christmas-photobooth-lemon.vercel.app)

**Made by [@madsinmaking](https://www.instagram.com/madsinmaking/) on Instagram →**

<a href="https://www.instagram.com/madsinmaking/"><img src="docs/instagram.svg" height="28" alt="Instagram @madsinmaking"></a>

### [▶ Try it live](https://christmas-photobooth-lemon.vercel.app)

<a href="https://christmas-photobooth-lemon.vercel.app"><img src="docs/screenshot.jpg" width="720" alt="Christmas Photobooth"></a>

</div>

> [!NOTE]
> **The online booth closes for the year on Christmas.** December 25 is its last day. To use it any time, [run your own copy](#run-your-own-copy) and add `?open` to the URL.

## What it does

- Records a vertical 9:16 video of you while it takes 4 or 8 photos (pick under the shutter button).
- The camera screen shows the same wider framing as the photos, so you can see everything that will be in the strip.
- A 3-2-1 countdown before each photo shows on screen only, never in the video.
- Each photo gets a flash and a shutter click, then pops up in black and white on the video, just like the trend.
- At the end, a 2" × 6" photo strip prints out with the number of days until Christmas. With 8 photos you get a 4" × 6" sheet: two strips side by side.
- Switch the printed photos between **B&W** and **Color** on the print screen. Color is exactly what the camera saw, with no filter or effects. The pop-ups in the video stay black and white.
- Tap **Save Video** (MP4 in Chrome and Safari) or **Print Photo**, which downloads a US Letter page at 300 DPI with dotted cut lines that prints at real booth-strip size at 100% / "Actual size".

Add "Last Christmas" from Instagram's sound library when you post.

## Run your own copy

1. **Get the code.** Clone it:

   ```bash
   git clone https://github.com/madisonho/christmas-photobooth.git
   cd christmas-photobooth
   ```

   Or click the green **Code** button above, choose **Download ZIP**, and unzip it.

2. **Start a local server.** The camera only works on `localhost` or HTTPS, so opening the file directly won't work. From the project folder, run:

   ```bash
   python3 -m http.server 8642
   ```

   (Python 3 comes with macOS. On Windows, use `py -m http.server 8642`.)

3. **Open it.** Go to http://localhost:8642 in Chrome or Safari and allow camera access. Outside November 1 to December 25 the booth is closed; add `?open` to the URL to try it any day.

4. **Put it online (optional).** Import the repo on [Vercel](https://vercel.com/new) or any static host. There's no build step, so the default settings work.

## Holiday season only

The booth is open from **November 1 through December 25**, by the visitor's own date. The rest of the year the curtain stays shut with a "Closed for the season" sign, and the camera is never requested. To change the dates, edit `SEASON` in `index.html`.

To see either state any day, add `?open` or `?closed` to the URL, for example http://localhost:8642/?closed. This works on localhost and on Vercel preview links, but the public site (`PUBLIC_HOST` in `index.html`, or any custom domain) ignores it.

## Files

- `index.html`: the whole app (no build step)

## Credits

- Fonts from [Google Fonts](https://fonts.google.com) (Courier Prime, Mulish, Pinyon Script, IM Fell English), under the SIL Open Font License.
- The song isn't included. Add "Last Christmas" from Instagram's sound library when you post.

## License

[MIT](LICENSE). Made by [@madsinmaking](https://www.instagram.com/madsinmaking/). If you post something made with this, please tag so that I can see!
