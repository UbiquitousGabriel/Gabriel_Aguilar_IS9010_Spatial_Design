# Where the Actor Stands

**Spatial Design Across Virtual and Physical Environments**
Gabriel A. Aguilar · IS 9010 Independent Study · Department of Entertainment Technology, New York City College of Technology, CUNY · Fall 2026
Faculty supervisor: Dr. David B. Smith · Center for Holistic Integration

Ten virtual rehearsal worlds, two theatrical sets (*RENT* and *Hamlet*) and a 1:50 scale model of the royal stair in *Hamlet*.

## Viewing

Open the site through GitHub Pages. Everything on the page can be seen without a password: every image and film is shown as a watermarked preview.

## Access

The original files (reports, the atlas, Blender scenes, films, renders, models and records) are kept in `vault/` as encrypted copies. To open them, use **Locked** in the top right corner of the site and enter the password. Unlocking:

- removes the watermarks from the images and films on the page
- lets every link in the library open or download the original file

The password is not stored anywhere in this repository. Files are sealed with AES-256-GCM using a key derived from the password with PBKDF2-SHA256 (see `vault/meta.json`), and they are decrypted in your browser. Unlocking lasts until the browser tab is closed, or until you choose **Lock again**.

## Layout

| Folder | Contents |
| --- | --- |
| `index.html` | The study viewer |
| `preview/` | Watermarked images and films shown to the public |
| `vault/` | Encrypted originals, mirroring the original archive layout |
| `Media/Type/` | Tinos typeface (SIL Open Font License) |

© 2026 Gabriel A. Aguilar. All rights reserved.
