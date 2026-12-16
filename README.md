# Gesture Keyboard

[Open the live keyboard](https://gesture-keyboard.apoorvdarshan.com) and allow camera access. You can type with one or both hands on a keyboard overlaid on your mirrored camera feed. The text appears at the top of the page, ready to download.

## Try typing HI

1. Hold an open hand up to the camera. Move the green dot on your index fingertip over **H**.
2. Keep your index finger pointing up and curl your middle, ring and little fingers. The key glows red and **H** appears in the preview.
3. Open your hand again before moving to **I**, then curl the same three fingers to type it.

**Open your hand to travel between keys.** Pointing as you move can type every key you cross.

| To… | Do this |
| --- | --- |
| Repeat a letter | Keep pointing at it. The key repeats about every half second. |
| Add a space | Point at **Space**. |
| Delete the last character | Point briefly at **⌫**. Holding it repeats the deletion. |
| Save your text | Point at **↵**. This starts a download of `typed_text.txt` and clears the preview. |

The keyboard types only into this page. Save before refreshing or closing the tab.

## See it in action

https://github.com/user-attachments/assets/a3f89db4-91a1-4344-9447-34efa223eb55

## Run locally

With Git and Python 3 installed:

```sh
git clone https://github.com/apoorvdarshan/gesture-keyboard.git
cd gesture-keyboard
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000 and allow camera access. There's no build step. Keep an internet connection available for MediaPipe and the icon fonts.

## How it works

Google MediaPipe Hands tracks up to two hands in the browser. [The JavaScript](script.js) maps each index fingertip to the mirrored video, draws its dot on a canvas and checks which key lies underneath. It reads the other fingers to distinguish hovering from typing. The [HTML keyboard](index.html) uses [responsive CSS](style.css) to fit desktop and mobile screens.

Camera frames and typed text stay in the browser. The page loads assets from jsDelivr and cdnjs. On the live site, the [visitor counter](visits.js) stores the last counted UTC date in local storage to avoid counting repeat visits that day. It uses no cookies and skips local runs.

Created by [Apoorv Darshan](https://github.com/apoorvdarshan) · [Source code](https://github.com/apoorvdarshan/gesture-keyboard) · [MIT license](LICENSE)
