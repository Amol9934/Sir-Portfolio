# Dr. Prasanta Kumar Roy — Academic Homepage

One static page: `index.html` (inline CSS and JS, no build step).

```
site/
├── index.html
├── README.md
└── assets/
    ├── cv.pdf              <- TODO: add the CV here, then un-comment the "cv" links in index.html
    └── img/
        ├── profile.jpg     <- portrait (600x600, square)
        └── gallery-1..4.jpg
```

## Add or change a paper

Open `index.html` and find `var PUBS = [` near the bottom. Add one line:

```js
{type:"journal", year:2026, key:"roy2026short", topics:["iot"], title:"Exact title", authors:["First Author","Prasanta Kumar Roy"], journal:"Journal Name", vol:"12", no:"3", pages:"100–120", doi:"10.xxxx/xxxxx", pdf:"assets/papers/roy2026.pdf", abs:"Official abstract text"},
```

- `topics`: one or more keys from `var AREAS` (`veh`, `iot`, `mob`, `cell`, `wsn`, `oth`). To add a new research area, add a line to `AREAS`.
- `abs`: optional abstract. It shows an [Abstract] button.
- Numbers like [J14] and the counts at the top are made automatically.

- `type`: `journal`, `conference`, `chapter` or `patent`. For a conference, use `booktitle:` in place of `journal:`.
- `vol`, `no`, `pages`, `doi`, `pdf` are optional. Leave out what you don't have.
- The name `Prasanta Kumar Roy` is set in bold automatically.
- Papers are grouped by type and then by year (newest first). The BibTeX is made from these fields.

## Change other text

Search `index.html` for the section (`ABOUT`, `NEWS`, `MENTORING`, `EXPERIENCE`, `CONTACT`) and edit the HTML.
Search for `TODO` to see what is still missing.

## Deploy to GitHub Pages

```bash
cd site
git init
git add .
git commit -m "Academic homepage"
git branch -M main
git remote add origin https://github.com/<username>/<username>.github.io.git
git push -u origin main
```

On GitHub: **Settings → Pages → Source: Deploy from a branch → main / (root)**.
The site will be at `https://<username>.github.io/` after a minute or two.
