# bonflow.ch

Static website for [BonFlow](https://github.com/bonflow), German (`/`) and English (`/en/`).
Plain HTML and CSS, no build step. Published with GitHub Pages at <https://bonflow.ch>.

```
index.html          German page
en/index.html       English page
assets/style.css    shared styles
assets/logo.svg     logo with wordmark
assets/favicon.svg  icon only
```

Both pages have the same structure. When you change content, change it in both files.

## Checks and deploy

The `pages` workflow validates the HTML (`html-validate`, config in `.htmlvalidate.json`) and
checks that every local link points to an existing file. On pull requests it only checks; on
`main` it also deploys to GitHub Pages.

## One-time setup

1. **Pages:** Settings → Pages → Source: *GitHub Actions*.
2. **Domain:** Settings → Pages → Custom domain: `bonflow.ch`, then tick *Enforce HTTPS* once the
   certificate is ready. (With Actions deploys the domain is set here; a `CNAME` file is not used.)
3. **DNS** at the registrar:

   | Name | Type | Value |
   |---|---|---|
   | `bonflow.ch` | A | `185.199.108.153` |
   | `bonflow.ch` | A | `185.199.109.153` |
   | `bonflow.ch` | A | `185.199.110.153` |
   | `bonflow.ch` | A | `185.199.111.153` |
   | `www` | CNAME | `bonflow.github.io` |

   Optional IPv6: AAAA records `2606:50c0:8000::153` to `2606:50c0:8003::153`.
4. **Verify the domain** for the organization (Organization settings → Pages → Add a domain) so
   nobody else can claim it on GitHub Pages.
