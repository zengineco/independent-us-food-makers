# Independent US Food Makers — open datasets

Three datasets covering independent, non-conglomerate American food producers
that ship direct to consumers. Every record was researched and verified
individually rather than scraped from a directory.

| Dataset | Records | What it is |
|---|---:|---|
| [`independent-makers`](data/independent-makers.csv) | 1,467 | Independent US food makers with city, state and product category |
| [`halal-certified`](data/halal-certified.csv) | 33 | Halal-certified makers **with the certifying authority named** |
| [`kosher-certified`](data/kosher-certified.csv) | 58 | Kosher-certified makers **with the agency named** |

Each is provided as CSV and JSON.

## Why the certifier columns exist

Plenty of places list products labelled halal or kosher. Very few record **who
certified them**, and without that the label can't be checked — which is the only
thing an observant buyer is actually asking.

So a maker appears in those two tables only when the certifying body is
identifiable from the maker's own certification page or from the certifier's own
published directory. "Says halal on the label" does not qualify. That bar is why
the halal table has 33 rows rather than 300.

Agencies recorded include IFANCA, HFSAA, Islamic Services of America, Halal
Advocates of America and Halal Transactions of Omaha on the halal side; Orthodox
Union, Star-K, OK Kosher, Kof-K, the Chicago Rabbinical Council, Kosher
Supervision of America, EarthKosher, Scroll-K and several named local vaads on
the kosher side. Values are canonicalised, so OU and Orthodox Union are one
agency rather than two.

## What "independent" means here

Independently owned, and not a brand owned by a food conglomerate. Brands
acquired by a large parent are deliberately excluded, which is what separates
this from a general product directory. Where a maker has taken minority outside
investment but the founder still owns the company, it stays.

## Caveats worth reading before you use this

- **Certification changes.** It is often per-product rather than company-wide,
  and it lapses. Verify with the maker or the authority before relying on it.
- **Ownership changes.** Acquisitions happen faster than any dataset updates.
- **Geography.** ~950 of the 1,467 makers carry a resolvable city and state. The
  rest state no location publicly, so the `state` field is blank rather than
  guessed.
- **This is a curated set, not a census.** It reflects what one guide verified,
  and inclusion involved editorial judgement about quality. It is not every
  independent food maker in the United States.

## Fields

**independent-makers** — `maker`, `city`, `state`, `categories` (semicolon
separated), `url`

**halal-certified / kosher-certified** — `maker`, `certifier`, `city`, `state`,
`categories`, `url`

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Free to use, including
commercially. Attribution is the only condition.

```
5best2buy.com (2026). Independent US Food Makers [Data set].
Retrieved from https://www.5best2buy.com/data/
```

## Corrections

If a record is wrong — a certifier changed, a maker closed, an owner sold —
open an issue or [tell us](https://www.5best2buy.com/contact/) and it gets fixed
in the next version. Corrections from the makers themselves are especially
welcome.

Source and browsable versions: **https://www.5best2buy.com/data/**
