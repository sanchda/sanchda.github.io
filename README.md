# sanchda.github.io

The posts behind [david.kurchez.com](https://david.kurchez.com), which pulls this repository in as a submodule.
It reads `_posts/*.md` and `about.markdown`, and from the front matter `title`, `date` and `permalink`.

The site that used to be here only redirects now (`.nojekyll`: GitHub Pages serves the files as they are):

- `index.html`, `about/` and each post's old address (`YYYY/MM/DD/slug.html`) go to their pages on david.kurchez.com.
- `404.html` sends anything else to the same path there, which redirects old URLs itself.
- `feed.xml` is a last entry saying where the blog went.

New posts need nothing here beyond the `.md` file: they never had an old address.
