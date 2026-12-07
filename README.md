# NAVE · From Scent to Signal to Space

GitHub Pages package for the NAVE experience. `index.html` is the supplied v21 experience; `analysis.html` and the `css/`, `js/`, and `data/` folders come from the accompanying source archive.

## Publish with GitHub Pages

1. Create a GitHub repository and upload the contents of this folder to its root (keep `index.html` at the root).
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select your publishing branch (usually `main`) and **/(root)**, then save.
4. Open the HTTPS URL GitHub Pages provides. Camera and WebXR features require a secure context; GitHub Pages supplies HTTPS.

The experience loads its default recording from the HTML itself. The analysis page uses `data/student_a.csv` and `js/data.js`, which are included here. Third-party Three.js and MediaPipe modules load from their pinned/public CDN URLs, so the first load needs an internet connection.
