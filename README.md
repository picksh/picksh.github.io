# Anran Lin personal website

An English academic homepage, with a single-page research layout inspired by Jon Barron. Built with plain HTML and CSS; no build step or package installation is required.

## Publish on GitHub Pages

1. Create the repository `picksh/picksh.github.io` if it does not already exist. If it exists, preserve any existing files you want to keep before integrating this site.
2. Upload the contents of this directory to the repository root (not the enclosing folder).
3. In Settings → Pages, choose Deploy from a branch, select `main` and `/ (root)`, and save.
4. The expected address is https://picksh.github.io/ after GitHub finishes deployment.

## Edit

- `index.html`: biography (including prior research and education), publications, service, and links.
- `style.css`: typography, layout, responsive design.
- `assets/`: publication figures and SVG concept illustrations.
- No CV downloads or analytics are included.

Preview locally using `python3 -m http.server 8765` and open http://localhost:8765/.

SLoHa uses the author-supplied representative image, displayed in the same thumbnail layout as the other papers and linked to the full-size image. T4D is listed without an image in Others. The site currently omits a portrait; a portrait can be added without changing the text content.

## Figure sources

- Navigation: https://arxiv.org/html/2310.08873v3/patient-to-dog.png
- FashionTex: https://arxiv.org/html/2305.04451v1/new_teaser.png
- Refer-it-in-RGBD: https://arxiv.org/html/2103.07894v3/teaser.png
- Surgical embodied intelligence: https://med-air.github.io/SurRoL/temp1_files/SR_overview.png

Published-paper author lists were checked against the linked papers. The website includes K. W. Samuel Au for the navigation paper and lists Baoyuan Wang before Xiaoguang Han for FashionTex, matching the papers.

- SLoHa: author-supplied `representative image.jpg`.
