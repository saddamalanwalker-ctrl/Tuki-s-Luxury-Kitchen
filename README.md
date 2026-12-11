# টুকির লাক্সারি কিচেন | Tuki's Luxury Kitchen

A fully static Bengali cooking-video prompt studio designed for GitHub Pages. No Cloudflare, backend server, API key, build step, or external runtime dependency is required.

## Publish with GitHub Pages

1. Open this repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then press **Save**.
4. Wait for GitHub Pages to publish the site.

Expected website address:
https://saddamalanwalker-ctrl.github.io/Tuki-s-Luxury-Kitchen/

## What is included

- `index.html`: complete responsive Command Studio.
- 20 permanent Master Locks, automatically included in every generated episode prompt.
- Bengali episode form, prompt preview, copy and TXT download.
- Browser-local saving of episode fields and optional Tuki reference image.
- Child-safety constraints for a one-year-old character.
- Static hosting only; no server-side services.

## Important reference-image note

The reference image is stored in the browser's local storage on the device/browser where it is selected. It is not uploaded to this GitHub repository and is not automatically sent to any video-generation service. Attach the same approved reference image manually in the video tool for each generation. Browser data may be cleared by the user or browser settings, so keep a secure backup of the original image.

## Edit and maintenance

The permanent lock definitions are embedded in the `LOCKS` array inside `index.html`. Keep all 20 locks intact when updating the studio. Only episode-specific inputs should vary from one prompt to another.
