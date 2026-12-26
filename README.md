# Motion Captcha

A captcha whose characters are visible only while the image is moving. Pause it or take a screenshot and only noise is left.

## Usage

Download `index.html` and open it in a browser. There is nothing to install and it works offline.

Watch the noise for a few seconds, type the four characters and click **Verify**. A wrong answer generates a new code.

## How it works

The background noise moves in one direction and the noise inside the characters moves in the opposite one. Both are equally random, so a single frame does not reveal the text. The direction changes every few seconds and some of the dots are constantly replaced.

## Settings

The constants at the top of the script control the code length, alphabet, character size, speed and colors. If you change the code length or character size, adjust `WIDTH` and `GLYPH.spacing` to fit.

## Limitations

- Screenshots are not blocked, they just show noise.
- A screen recording combined with motion analysis can still recover the text.
- The answer is checked in the browser, so this is a demo. For production use, generate the frames and verify the answer on a server.
- The image flickers and has no audio alternative, so it is not accessible to everyone.
