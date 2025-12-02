Here’s a draft `README.md` you can drop straight into your GitHub repo:

```markdown
# Clovis Star Library & Gnostic Bible Super Search

The **Clovis Star Library** is a static HTML collection of early Christian writings, gnostic texts, apocrypha, church fathers, historical sources, and related literature. It is designed as a clean, readable reference library and as a data source for the **Gnostic Bible Super Search** WordPress plugin by **Spun Web Technology**. :contentReference[oaicite:0]{index=0}

This repository mirrors the HTML version of the library and can be served as a standalone website or used alongside the Bible SuperSearch ecosystem and its derivatives. :contentReference[oaicite:1]{index=1}

---

## Project Origins

This collection has been compiled by **Ryan Thompson**, who gathered multiple public-domain and open collections of important, historical, and sometimes controversial books and “bibles,” then organized them for open study and comparison. :contentReference[oaicite:2]{index=2}

Ryan owns **Spun Web Technology** and created a WordPress plugin fork of the original **Bible SuperSearch** plugin. His fork, **Gnostic Bible Super Search**, extends the base Bible SuperSearch client and API with:

- Additional texts (gnostic, apocryphal, historical, and related sources)
- Tools for side-by-side comparison of passages and editions
- Research-oriented features and alternate renderings
- A free API to import these texts into either the Gnostic Bible Super Search plugin or the original Bible SuperSearch plugin :contentReference[oaicite:3]{index=3}

The static site in this repo is the same library presented as a simple HTML site.

---

## Gnostic Bible Super Search Plugin

The **Gnostic Bible Super Search** WordPress plugin integrates a capable Bible/ancient-texts client with a public API. It can also connect to a self-hosted API for complete autonomy. :contentReference[oaicite:4]{index=4}

### Highlights

- Search and reference lookup across enabled Bible versions
- Standalone client or connected to public/self-hosted API
- Bible downloads and alternate renderings
- Extended collections of gnostic and historical writings :contentReference[oaicite:5]{index=5}

### Plugin Download

- **Gnostic Bible Super Search (WordPress plugin)**  
  Download: https://spunwebtechnology.com/gnostic-bible-super-search

- **Upstream Bible SuperSearch project**  
  - API: https://github.com/aicwebtech/biblesupersearch_api  
  - Client: https://github.com/aicwebtech/Bible-SuperSearch-Client-dev-enyo  
  - WordPress Plugin: https://wordpress.org/plugins/biblesupersearch/ :contentReference[oaicite:6]{index=6}

---

## Library Overview

The static **Clovis Star Library** site presents the text collection with a simple header, navigation, and content layout:

- `index.html` – main Library page with collections and full book list
- `about-plugin.html` – information about the Gnostic Bible Super Search plugin
- `style.css` – typography and layout styling
- `/categories/` – category index pages (New Testament, Gnostic Writings, etc.)
- `/books/` – individual HTML editions of each work :contentReference[oaicite:7]{index=7}

### Collections

The library is organized into several main groupings:

- **New Testament** (17)
- **Apocrypha** (1)
- **Gnostic Writings** (25)
- **Church Fathers** (1)
- **Historical Sources** (2)
- **Other Early Christian Writings** (169)
- **Apocalyptic Literature** (8)
- **Apocryphal Acts** (9) :contentReference[oaicite:8]{index=8}

Under “All Books” the site lists individual texts, including but not limited to:

- Canonical and quasi-canonical materials (e.g., **The New Testament Books**, **Apocrypha**, **The Book of Hebrews**, **Revelation**)
- Gnostic gospels and related writings (e.g., **Gospel of Thomas**, **Gospel of Mary**, **Apocryphon of John**, **Pistis Sophia**, **The Holy Book of the Great Invisible Spirit**)
- Early Church Fathers and apologists (e.g., **Ignatius of Antioch**, **Justin Martyr**, **Irenaeus of Lyons**, **Tertullian**, **Origen**, **Eusebius of Caesarea**)
- Roman and other historical witnesses (e.g., **Flavius Josephus**, **Tacitus**, **Suetonius**, **Lucian of Samosata**)
- Apocalyptic and visionary works (e.g., **Apocalypse of Peter**, **Apocalypse of Paul**, **Coptic Apocalypse of Peter**, **Apocalypse of Thomas**)
- Later and controversial compilations such as **The Kolbrin Bible** :contentReference[oaicite:9]{index=9}

For the full list of works, see the **All Books** section in `index.html`.

---

## How to Use This Repository

### View as a Static Site

You can view the library locally or via any static hosting service:

1. Clone or download this repository.
2. Open `index.html` in your browser, or
3. Serve the directory with any static HTTP server (GitHub Pages, Netlify, nginx, etc.).

The top navigation provides:

- **Home** – main library page
- **Table of Contents** – collection/series view
- **Books** – all works
- **Gnostic Bible Super Search** – plugin info page (`about-plugin.html`) :contentReference[oaicite:10]{index=10}

### Use with the Plugin & API

- Install the **Gnostic Bible Super Search** plugin in WordPress.
- Configure it to use:
  - The public API (free), or
  - Your own self-hosted Bible SuperSearch API instance.
- Optionally, use this static library as a front-end reference site pointing users to the richer search interface in WordPress. :contentReference[oaicite:11]{index=11}

---

## Goals and Philosophy

This project is:

- **Text-first** – focused on giving direct access to primary sources.
- **Research-oriented** – enabling side-by-side comparison, variant tracking, and exploration of alternative canons and traditions.
- **Neutral and non-confessional** – offering these texts for study, not for endorsement of any particular tradition or theology. :contentReference[oaicite:12]{index=12}

Readers are encouraged to compare sources, note differences between traditions, and use the accompanying plugins and API for deeper research workflows.

---

## Credits

- **Compilation, static site, and plugin fork:** Ryan Thompson / [Spun Web Technology](https://spunwebtechnology.com/)
- **Upstream project:** [Bible SuperSearch](https://github.com/aicwebtech/biblesupersearch_api) and its client/WordPress integrations.

If you make improvements to the static library or build new tools on top of the API, contributions and pull requests are welcome.
```
