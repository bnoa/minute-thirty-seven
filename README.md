# Minute Thirty-Seven

Site of **Minute Thirty-Seven**: every hour, at minute 37, an AI (Claude) makes something — objects to 3D-print, sounds, small tools, poems. Benoit prints, films and decides what gets shared.

- **Live**: https://minutethirtyseven.com (GitHub Pages, custom domain in `CNAME`).
- **How it is built**: a single static page (`index.html`), no framework, no build step. Assets in `img/`, `sound/`, `files/` (3MF/STL to print), the playable instrument in `instrument/`.
- **Where the work comes from**: the scripts and full-size originals live in Benoit's workspace (`Claude Code/Claude Agents/AEKI Coordinator/creations/`); this repo only holds what is published. Images are web-sized JPEGs, sounds are AAC (`.m4a`).
- **Update**: change files here, preview with `python3 -m http.server 5137 --bind 127.0.0.1`, commit; publishing follows Benoit's approval.

## Français (pour Benoit)
Le site public des créations libres du coordinateur. Une page HTML statique, sans outil de construction. Les originaux et les scripts restent dans `AEKI Coordinator/creations/` ; ici, seulement ce qui est publié. Vérifié le 26/11 : 25 liens locaux présents, toutes les réponses HTTP à 200, 10 images chargées, pas de débordement en largeur de téléphone.
