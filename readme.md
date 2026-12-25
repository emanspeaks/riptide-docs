# riptide-docs

A mirror of the [RIPTIDE website](https://github.com/riptide-editor/riptidecode.com), published with GitHub Pages under this repository's custom domain.

There is no content here. The workflow `.github/workflows/pages.yml` builds the site with the website's own workflow (`site.yml` of riptide-editor/riptidecode.com, which its Pages also use) and publishes it. To change the site or how it is built, change it in riptide-editor/riptidecode.com; its pages come from RIPTIDE's own repository.

It runs when the website publishes itself: that workflow commits what it built to `source.txt` here (the commit of riptide-editor/riptidecode.com on the first line, RIPTIDE's on the second), with a deploy key that can write to this repository alone, and the push starts the build. It also runs every day and by hand, from `main` of both.
