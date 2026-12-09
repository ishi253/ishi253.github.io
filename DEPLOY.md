# Deployment guide

Live site: https://ishi253.github.io

## How it works
Pushing to `main` deploys the site. GitHub Pages builds it with Jekyll, so
there is nothing to build or upload yourself.

## Publish a post
1. Get the latest copy:

       cd ~/Downloads/projects/ishi253.github.io
       git pull

2. Create the post. The filename must be `YYYY-MM-DD-short-name.md`.

       cp _templates/post.md _posts/YYYY-MM-DD-short-name.md

3. Write it. Fill in `title`, `tags` and `summary` at the top.
4. Put figures in `assets/img/short-name/` and link them like this:

       ![description]({{ "/assets/img/short-name/fig1.png" | relative_url }})

5. Deploy:

       git add -A
       git status        # check what is about to become public
       git commit -m "Add post: short name"
       git push

## Check the deployment
    gh api repos/ishi253/ishi253.github.io/pages/builds/latest --jq '{status, commit, error}'

`built` means it is live; `errored` means the previous version stays up.
Hard-refresh the browser (Ctrl+Shift+R) if you still see the old page.

## Troubleshooting
| Problem | Likely cause |
|---|---|
| Post is missing | Date is in the future (builds use UTC), or the filename is wrong |
| Build errored | Bad front matter, or `{{` / `{%` in the text. Wrap that part in `{% raw %}` and `{% endraw %}` |
| Math shows as text | Use `$$...$$`, including for inline math |
| Math turns into a table | Use `\vert` instead of a pipe character |

## Undo a bad deploy
    git revert HEAD      # reverses the latest commit
    git push

The repo is public: reverting or deleting a file does not remove it from history.
Never commit private files, including drafts.

## Set up on another machine
    git clone git@github.com:ishi253/ishi253.github.io.git
    cd ishi253.github.io
    git config user.email "183167702+ishi253@users.noreply.github.com"
