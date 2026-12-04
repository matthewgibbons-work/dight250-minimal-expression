# Minimal Expression

A two-page website that defines Saturday-morning pop culture with as little as possible.

- **Home** (`index.html`): one sound clip, the opening narration of Superman (Fleischer Studios, 1941), with its transcript, and one font, Bungee.
- **Four colors** (`items.html`): three shows (Scooby-Doo, Where Are You!; The Jetsons; Schoolhouse Rock!), each defined by four colors and one font.

It was built for DIGHT 250 as a teaching example. It uses only HTML and CSS: no JavaScript, no build step, and no frameworks. All the styles are in one file, `style.css`, with a short comment above each section. The fonts come from Google Fonts.

## Files

- `index.html`: the home page, with the clip
- `items.html`: the four-colors page
- `style.css`: the styles for both pages
- `media/superman-1941.m4a`: the audio clip (public domain)
- `media/superman-1941-transcript.txt`: the clip's transcript

## View it locally

Download or clone this folder, then open `index.html` in a web browser (double-click it, or drag it onto a browser window). Every link and file path is relative, so the pages work straight from the folder. You need an internet connection for the Google Fonts to load; without one, the pages fall back to a plain font.

## View it on GitHub Pages

The site is published from the `main` branch at:

https://matthewgibbons-work.github.io/dight250-minimal-expression/

To set this up in your own copy: on GitHub, open the repository's **Settings**, choose **Pages**, set the source to **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, and save. After a minute or two the site appears at `https://<your-user-name>.github.io/<repository-name>/`.
