# dealer-widget-test

TEST pages by Dealer Finance Group to try the dealer finance widget (dfg-crm#314, dfg-crm#352). Not a real dealer. `noindex`. Synthetic TEST data only — never enter real customer details.

- `index.html`: plain website embed (points at **PROD** with the internal TEST widget key).
- `listing.html`: one car listing with `data-price`, `data-make`, `data-model`, and a no-code link (points at **PROD** — **do not merge into `main` until `dfg-portal#142` is deployed to production**, as pushes to `main` auto-publish to GitHub Pages).
- `uat-listing.html`: UAT listing test page pointing at `https://uat-portal.dealerfinancegroup.com.au` (valid price, `$35,990.50`, `POA`, empty price, and no-code link). Replace `wk_REPLACE_WITH_UAT_TEST_KEY` with a UAT TEST widget key whose allowed origin includes `https://dfg-digital.github.io`.
