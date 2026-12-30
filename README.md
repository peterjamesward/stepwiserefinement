# Stepwise Refinement website

Static site published to GitHub Pages from `site/` by `.github/workflows/pages.yml`
on every push to `main`. The only build step adds the Mapbox token to GPXmagic.

| Path | Content |
|---|---|
| `site/index.html`, `site/style.css` | Home page |
| `site/about/`, `site/evolve/` | Text pages (`evolve` is not linked from anywhere) |
| `site/chainhome/` | Compiled Chain Home app ([source](https://github.com/peterjamesward/chain_home)) |
| `site/GPXmagic/` | Compiled GPXmagic 3.16 app ([source](https://github.com/peterjamesward/GPXmagicV3)) |

The two apps are copies of the files previously served from S3, not builds of
the current source.

Preview locally with `python3 -m http.server -d site` and open
<http://localhost:8000>.

## Mapbox token

GPXmagic's maps need the `MAPBOX_TOKEN` secret, set in **Settings >
Environments > github-pages**. Use a public (`pk.`) token restricted to the
site's addresses: the deployed `main.js` contains it, so anyone can read it.
When the address changes, add the new one to the token's allowed list.

Local previews have no token, so maps do not work there.

## First deployment

In the repository's **Settings > Pages**, set **Source** to **GitHub Actions**,
then merge to `main`. The site appears at
<https://peterjamesward.github.io/stepwiserefinement/>.

## Moving stepwiserefinement.co.uk

The domain currently forwards to the old S3 website.

1. Verify the domain under your GitHub account's **Settings > Pages**.
2. In this repository's **Settings > Pages**, set the custom domain to
   `www.stepwiserefinement.co.uk`.
3. At the registrar, remove the forwarding and set these records:

   | Host | Type | Value |
   |---|---|---|
   | `@` | A | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` |
   | `@` | AAAA | `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` |
   | `www` | CNAME | `peterjamesward.github.io` |

   Leave the MX (Mailgun) and SPF TXT records unchanged, or email will break.
4. Once the certificate is issued, enable **Enforce HTTPS**.
5. Check the site, then retire the S3 bucket.

## Known limitations of GPXmagic

- **Connect to Strava does not work.** The client secret was removed from the
  compiled app; do not add one back to this public repository.
- The `awsapprunner.com` service it calls for recent locations did not respond
  at migration time.
