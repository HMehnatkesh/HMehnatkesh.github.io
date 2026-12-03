# hmehnatkesh.github.io

Personal academic website of Hossein Mehnatkesh, PhD candidate in Mechanical Engineering at the University of Alberta.
The site is built with Jekyll and the [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) theme.
GitHub Actions builds and deploys it to GitHub Pages on every push to `main`.

## Where the content lives

| Page | File |
|---|---|
| Home | `index.md` |
| About, Education, Publications, Projects, Experience, Honors, Contact | `_tabs/*.md` |
| Project detail pages | `projects/*.md` |
| Sidebar links | `_data/contact.yml` |
| Site title, tagline and description | `_config.yml` |

## Run locally

```shell
bundle install
bundle exec jekyll serve
```

Then open http://127.0.0.1:4000.

## Privacy

Do not commit a CV or resume PDF or a phone number to this repository.
The CV is shared on request by email.
