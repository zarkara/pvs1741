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
Each visitor sees an offer code that matches the ad or link they came from. The front desk records the code at checkout.

| Code | Where they came from | Link to use |
|---|---|---|
| G50 | Google ads | `/?c=g` |
| F50 | Facebook and Instagram ads | `/?c=f` |
| M50 | Social posts and bio links | `/social` |
| Y50 | YouTube | `/youtube` |
| W50 | Westchase WOW magazine | `/wow` |
| P50 | Flyers and partner businesses | `/flyer` |
| N50 | Not known, or typed the address | `/` |

The offer is the same for every code. A visitor who returns within 90 days on the same phone keeps their code.

Google Analytics (`GA4_ID` in `index.html`) records the page view and taps on Call, Book and Directions, each with its code. `META_PIXEL_ID` is empty, which means off.

## Listings and partners
The tiles above the footer link to directories and partner sites. To add one, copy a whole `<li>...</li>` line in the `partners` section of `index.html` and change its link, picture and text. Analytics records taps as `partner_tap`.
