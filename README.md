# Moto Market — blank holding site

On 2026-12-12 motolubebangladesh.com was emptied to a blank page, ready for a new design.

## What is live
- `index.html`: a blank white page (not indexed by search engines).
- `robots.txt`: asks search engines to stay away.
- `.htaccess`: HTTPS only, read-only (GET/HEAD), every other path returns 404,
  hidden files and scripts are refused, strict security headers.

## What was kept (nothing was deleted)
- The Supabase project: database (content, revisions, orders, staff), photo
  storage, staff logins and the `moto-admin` function.
- The public order/booking function `moto-request` was switched off (it answers
  410 Gone) so nobody can send orders to a site that has no shop.
- All accounts, keys and the cPanel deploy.

## Restore the old site
The last live version is commit `ba23a3c57062cc50011fe2ce9cae1a1dc584a4bc`
(merge of PR #34). To bring it back on `main`:

    git checkout ba23a3c57062cc50011fe2ce9cae1a1dc584a4bc -- .
    git rm -q .htaccess
    git commit -m "Restore Moto Market site"

Then redeploy `moto-request` from `supabase/functions/moto-request` and push.
A full offline copy is in moto-backup-2026-12-12.zip (code, published content,
orders, staff, 308 photos; checksums in SHA256SUMS).
