# Crowdsec scenario — `Guezli/vaultwarden-slow-bf` (Vaultwarden)

> Detect **slow / distributed** bruteforces against [Vaultwarden](https://github.com/dani-garcia/vaultwarden).
> Companion to the official [`Dominic-Wagner/vaultwarden-bf`](https://hub.crowdsec.net/author/Dominic-Wagner/scenarios/vaultwarden-bf) hub scenario.

## Why this exists

The hub scenario `Dominic-Wagner/vaultwarden-bf` is tuned for *fast* bursts:

```yaml
capacity: 5
leakspeed: 1m   # 1 token leaks every minute
```

That works when one IP makes 6+ failed master-password attempts in <5 minutes. But many real-world bruteforces against password managers are deliberately **slow and distributed**: a botnet of small VPSes each tries 1-2 master-password attempts per hour against the same account, hoping to stay below per-IP rate-limit thresholds. With a 1-minute leakspeed, the bucket leaks faster than the attacker fills it, so the hub scenario never triggers.

This scenario fills exactly that gap, with leakspeed in *hours* instead of minutes. Run it **alongside** the hub scenario — both detect different attack shapes.

## What it does

```yaml
type: leaky
groupby: evt.Meta.source_ip
capacity: 2
leakspeed: 3600s    # 1 token leaks every 1h
blackhole: 4h
```

→ **3 failed Vaultwarden auths from the same IP within ~3 hours** trigger a ban.

The filter matches the same metadata the hub parser `Dominic-Wagner/vaultwarden-logs` already extracts — covering all four Vaultwarden-failed event types (login, admin, 2FA TOTP, 2FA email).

## Installation

This repo is **not in the official Crowdsec Hub**, so `cscli scenarios install` won't find it. Use the bundled installer instead.

### One command, done

```bash
curl -fsSL https://raw.githubusercontent.com/Guezli/crowdsec-vaultwarden-slow-bf/main/install.sh | sudo bash
```

That's it. The script handles everything end-to-end and exits when it's done. Re-run anytime to upgrade (idempotent).

### How [`install.sh`](install.sh) works

A ~110-line bash script, six steps, then exits.

| Step | What it does | If already done |
|---|---|---|
| 1 | Checks `cscli` is on PATH | aborts if Crowdsec isn't installed |
| 2 | Installs `Dominic-Wagner/vaultwarden` collection (provides the parser this scenario depends on) | skipped |
| 3 | Detects a Vaultwarden Docker container by name pattern; if found, writes a docker-source acquisition | skipped if any vaultwarden acquisition already exists |
| 4 | Downloads `scenarios/vaultwarden-slow-bf.yaml` from this repo | skipped if byte-identical |
| 5 | `systemctl reload crowdsec` | warns if Crowdsec isn't active |
| 6 | Verifies the scenario shows up in `cscli scenarios list` | aborts with error if not |

The script makes **no other changes** — no profiles, bouncers, or non-vaultwarden acquisitions touched.

### Verify it worked

```bash
sudo cscli scenarios list | grep vaultwarden-slow-bf
sudo cscli alerts list --scenario Guezli/vaultwarden-slow-bf --since 24h
```

### Manual install (if you'd rather inspect every change)

```bash
# 1. Make sure the hub parser is installed
sudo cscli collections install Dominic-Wagner/vaultwarden

# 2. Acquisition (Docker example)
sudo tee /etc/crowdsec/acquis.d/vaultwarden-slow-bf.yaml >/dev/null <<'EOF'
source: docker
container_name:
  - vaultwarden-vaultwarden-1
labels:
  type: Vaultwarden
  program: vaultwarden
EOF

# 3. Scenario
sudo curl -fsSL -o /etc/crowdsec/scenarios/vaultwarden-slow-bf.yaml \
  https://raw.githubusercontent.com/Guezli/crowdsec-vaultwarden-slow-bf/main/scenarios/vaultwarden-slow-bf.yaml

# 4. Reload
sudo systemctl reload crowdsec
```

For file-based Vaultwarden setups (non-Docker), use a `source: file` acquisition pointing at Vaultwarden's log file with `labels.type: Vaultwarden, program: vaultwarden`.

## Threshold math

The rule of thumb for slow-distributed detection:

```
capacity / leakspeed_per_hour < expected_BF_rate_per_hour
```

With `capacity: 2, leakspeed: 3600s` the threshold lands at **2 fails/h** sustained. Realistic master-password bruteforces produce slowly-paced patterns (1-2 fails/h per IP) that the hub bucket never accumulates because it leaks faster.

False positives from typo-prone real users? Practically excluded — nobody mistypes their master password 3 times within 3 hours.

## Requirements

| Component | Source |
|---|---|
| Parser `Dominic-Wagner/vaultwarden-logs` | Crowdsec hub (auto-installed via `cscli collections install Dominic-Wagner/vaultwarden`) |
| Acquisition for Vaultwarden | docker source for the Vaultwarden container OR file source for its log file, with `labels.type: Vaultwarden` |

## Tuning

Defaults are tight enough for a single-user / family-sized Vaultwarden where master-password fat-fingers are rare:

If you have many concurrent users (e.g. company-wide Vaultwarden) and see legit retries:

- raise `capacity` to `3` — needs 4+ failures
- raise `leakspeed` to `7200s` (2h) — bucket leaks slower

If you want stricter detection (you trust your users to never typo):

- lower `capacity` to `1` — 2nd failure overflows
- shorten `leakspeed` to `1800s` (30 min)

Beware: Apple Keychain / Bitwarden CLI sometimes retry quickly after a token expires. Watch your initial alerts for false positives before tightening too far.

## False-positive considerations

- A user who genuinely typos 3 times within 3h **will** be banned for 4h
- Mitigation: whitelist office IP / VPN range via `crowdsecurity/whitelists` or a custom whitelist
- For multi-tenant Vaultwarden raise `capacity` to 3-4

## Pairs well with

- **`Dominic-Wagner/vaultwarden-bf`** — official hub scenario for fast-pattern bruteforces. Run both together for full coverage.
- **`Dominic-Wagner/vaultwarden-bf_user-enum`** — detects user-enumeration patterns (different IP, different usernames against the same account list).
- **[`Guezli/postfix-sasl-bf`](https://github.com/Guezli/postfix-sasl-bf)** — same slow-distributed pattern for SASL on postfix.

## Detection background

Built and validated against a single-user Vaultwarden behind a public reverse proxy where slow-distributed master-password attempts arrive most weeks. The threshold math (`capacity / leakspeed`) was chosen to catch attackers averaging ≥1 attempt/hour per IP, while still tolerant to clumsy humans.

## License

MIT — see [LICENSE](LICENSE).
