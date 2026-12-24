# YMG uptime monitor

A recurring check of the public YMG Consulting Services websites. For each host it
checks that:

- the site answers over HTTPS with the expected status;
- the TLS certificate is valid;
- the certificate has at least 14 days left.

A failed run emails the repo owner. [RUNBOOK.md](RUNBOOK.md) says what to do
for each kind of failure.

It runs on GitHub Actions (`.github/workflows/host-check.yml`) and uses only the
Python standard library. It needs no secrets and only reads public pages. The repo is public
so the runs don't use the private-repo Actions minutes.

It is scheduled hourly, but GitHub delays and skips scheduled runs. From
20 November to 24 December 2026 a run came about every 8 hours (median), and the
longest gap was 26 hours. It catches expiring certificates and long outages. It
can miss a short outage completely.

```bash
python check_hosts.py            # check every host
python check_hosts.py --min-days 400   # force a failure to test the alert
python -m unittest -v            # unit tests
```
