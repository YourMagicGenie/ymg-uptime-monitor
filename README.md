# YMG uptime monitor

A daily check of the public YMG Consulting Services websites. For each host it
checks that:

- the site answers over HTTPS with the expected status;
- the TLS certificate is valid;
- the certificate has at least 14 days left.

A failed run emails the repo owner. [RUNBOOK.md](RUNBOOK.md) says what to do
for each kind of failure.

It runs on GitHub Actions (`.github/workflows/host-check.yml`) and uses only the
Python standard library. It needs no secrets and only reads public pages. The repo is public
so the runs don't use the private-repo Actions minutes.

It is scheduled once a day at 06:17 UTC, but GitHub can start scheduled runs hours
late or skip them. It catches expiring certificates and long outages. It can miss
an outage that starts and ends between two runs.

```bash
python check_hosts.py            # check every host
python check_hosts.py --min-days 400   # force a failure to test the alert
python -m unittest -v            # unit tests
```
