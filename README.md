# Spotting SQL Injection in Access Logs

A simple, practical look at how to read web access logs to catch SQL injection attempts, decode encoded payloads, and see if the attack actually worked.

## What to Watch For in Logs
- **User input without cleaning:** When a site takes input straight into a database query, characters like quotes (`'`), dashes (`--`), parentheses, or SQL words (`SELECT`, `UNION`, `WHERE`, `OR`) stand out.
- **URL encoding:** Attackers often encode symbols (like `%27` for `'`), so decode safely to read what was really sent—and never upload sensitive company logs to random public sites.
- **Bots vs. normal traffic:** Spikes in requests per second, tool names in the User-Agent, or big jumps in response sizes can point to automated scanners or successful queries.

## Case Breakdown (`sql injection-apache access logs.txt`)
- **Attacker IP:** `192.168.31.167`
- **Exploitation start time:** `01/Mar/2022:08:35:14` (first single-quote test `?id=%27` after normal `id=1` and `id=2` checks, followed by `' OR 1=1` and `UNION SELECT` payloads for `version()` and `user()`)
- **Did the attack succeed?** `Y` (requests returned `200` with shifting response sizes like `4559`, `4809`, and `4790` as payloads ran)
- **Attack type:** `Classic` (in-band / same-channel results showing up directly in responses)

## Disclaimer
Created for educational and hands-on security practice in a simulated environment.