
# Vyro Charts Privacy Policy

This policy covers the Vyro Charts module for Ignition ("Vyro Charts", "the module"), published by 42 App Lab ([42applab.com](https://42applab.com)). Vyro Charts runs on an Ignition Gateway that you or your organization operate.

## Vyro Charts collects no data

The module does not collect, count, store or send any data about you, your users, your Gateway, your projects or your charts. It has no analytics, no tracking and no error reporting. Charts are drawn in the browser by the libraries inside the module; sessions load nothing from the internet.

42 App Lab receives nothing from the module.

## The update check

The module's settings page (Config → Vyro Charts → Settings on Ignition 8.1, Platform → Vyro Charts → Settings on 8.3) has one setting, **Check for updates**, which is on by default. When it is on, the Gateway asks GitHub about once a day for the latest Vyro Charts release, with a plain request to the public address `https://api.github.com/repos/42applab/vyro-charts/releases/latest`, and shows a newer version on that page.

- The request carries nothing about your Gateway: no version, id, name or address of yours.
- Like any web request, it reaches GitHub from your Gateway's IP address. GitHub handles that under the [GitHub General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). 42 App Lab does not receive it.
- On Ignition 8.1, **Install now** downloads the newer module file from the Vyro Charts releases on GitHub, which is the same kind of request.

To turn it off, untick **Check for updates** and save. To keep it off for good, add `-Dvyro.updatecheck=false` to the Gateway's `ignition.conf` and restart. A Gateway without internet access simply finds no update and writes no errors about it.

## Questions

Open an issue in the [Vyro Charts repository](https://github.com/42applab/vyro-charts/issues).

## Changes

If a future version ever sends anything else, this policy and the release notes will say so before that version is released.
