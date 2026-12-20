# Orthodox Portland (static site)

Jekyll site for GitHub Pages. Edit `_data/churches.yml` to change the church list; edit the `.md` files for page text; edit `_config.yml` for the email, Facebook link and map ID.

## Preview locally (optional)
    bundle install
    bundle exec jekyll serve      # http://localhost:4000

## Publish
1. Push this folder to a new GitHub repo.
2. Settings > Pages > deploy from the `main` branch (root).
3. Test at the github.io address first. If it is a project site (user.github.io/repo), set `baseurl: "/repo"` in `_config.yml`.
4. When ready to switch: add a file named `CNAME` containing `www.orthodoxportland.org`, set `baseurl: ""`, point DNS at GitHub Pages (see GitHub's custom domain docs), then tick "Enforce HTTPS".
5. Keep the old WordPress hosting until the new site is live over HTTPS.
