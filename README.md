# PetSmart Veterinary Services Westchase: new-client offer page

A one-page site with the new-client offer. Booking, services and website links go to pvshospitals.com/fl/tampa/westchase-1741/.

- `index.html`: the page, including its styles and scripts
- `assets/`: photos, logo and fonts

## Custom address
Planned address: `offers.pvswestchase.com`

1. In your GitHub account settings, Pages, verify the domain.
2. In this repository's Settings, Pages, enter the custom domain and save.
3. Then, at the domain's DNS provider, add a CNAME record: host `offers`, value `zarkara.github.io`.
4. When the check passes, tick "Enforce HTTPS".

Keep this order. A DNS record that points to GitHub before the domain is claimed can be taken over by someone else.

## Tracking
Near the bottom of `index.html`, put the Meta Pixel ID and Google Analytics ID between the quotes. Empty means off.
