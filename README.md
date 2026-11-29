# jacobkearin.github.io

Personal website for [kearin.io](https://kearin.io).

## Local development

Use the Ruby version in `.ruby-version`, then run:

```sh
bundle install
bundle exec jekyll serve
```

## Render deployment

Create a Render Blueprint from this repository to use `render.yaml`, or
create a Static Site manually with these settings:

| Setting | Value |
| --- | --- |
| Branch | `main` |
| Build command | `bundle install && JEKYLL_ENV=production bundle exec jekyll build` |
| Publish directory | `_site` |

Verify the Render URL before adding `kearin.io` as a custom domain and
switching its DNS records.
