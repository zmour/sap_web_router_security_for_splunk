# SAP Web and Router Security for Splunk

**Download:** [sap_web_router_security_for_splunk-1.0.0.tgz](https://github.com/zmour/sap_web_router_security_for_splunk/raw/main/dist/sap_web_router_security_for_splunk-1.0.0.tgz)

![Overview, with demo data](.github/overview.png)

Requests to the web services of SAP and connections through SAProuter: errors, sources, risky services that answer, scans. 3 alerts.

- Version: 1.0.0
- Author: Ali Zemour (ali.zemour@gmail.com)
- Needs: SAP Web and Router Logs Add-on for Splunk

## Install

Install the app on your search heads. No setup.

## What it writes

Nothing: the app only reads. The alerts are disabled.

## Limits

- The access log must use the format CLF
- SAP is a trademark of SAP SE, which has no link with this app

## Indexes

The searches look in these indexes. Change the macro in Settings, Advanced search, Search macros, if your data is elsewhere.

- sap_index: index IN (main, sap)

## License

Apache-2.0. Bundled libraries keep their own license.

## Screenshots

The values are samples.

![Router](.github/screenshots/1_router.png)

![Sources](.github/screenshots/2_sources.png)

![Web](.github/screenshots/3_web.png)

![Guide](.github/screenshots/4_guide.png)
