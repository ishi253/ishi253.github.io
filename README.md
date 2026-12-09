# ishi253.github.io

ML paper writeups, built by GitHub Pages (Jekyll).

## New post
    cp _templates/post.md _posts/YYYY-MM-DD-short-name.md
    # edit, then
    git add -A && git commit -m "Add post" && git push

Figures go in `assets/img/short-name/`. Posts dated in the future are not shown.

## Math
- Use `$$...$$` for both inline and display math (single `$` is not supported).
- Display math needs a blank line before and after.
- Use `\vert` instead of `|`, which Markdown can read as a table.
