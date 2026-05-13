# BunnyBrute

A lightweight Python tool for testing credentials against RabbitMQ / AMQP brokers. Supports single targets or bulk target lists, credential spraying, TLS, configurable delays, jitter, and more.

> **Legal notice:** This tool is intended for authorized penetration testing and security assessments only. Unauthorized use against systems you do not own or have explicit permission to test is illegal. Use responsibly.

---

## Features

- Spray a single credential pair or full username/password lists
- Accepts multiple targets from a file (`host` or `host:port` per line)
- Multi-port scanning per target
- TLS/AMQPS support
- Configurable delay and jitter between attempts to reduce noise
- Cap total attempts with `--max-attempts`
- Early exit on first success with `--stop-on-success`
- Automatic missing-dependency detection with install instructions

---

## Requirements

- Python 3.7+
- [pika](https://pypi.org/project/pika/)

### Install dependencies

**pip:**
```bash
pip install pika
```

**apt (Debian/Ubuntu):**
```bash
sudo apt install python3-pika
```

If any required library is missing when you run the script, it will print install instructions and exit before attempting any connections.

---

## Installation

```bash
git clone https://github.com/ExtonHoward/BunnyBrute.py
cd BunnyBrute
sudo apt install python3-pika
```

---

## Usage

```
python3 BunnyBrute.py --targets FILE [options]
```

### Arguments

#### Targets

| Argument | Description |
|---|---|
| `--targets FILE` | **(Required)** Path to a file of hosts, one per line. Each line can be a hostname/IP or `host:port`. |
| `--ports PORTS` | Comma-separated ports to try on targets that don't include a port. Defaults to `5672`. |
| `--vhost VHOST` | AMQP virtual host to authenticate against. Defaults to `/`. |

#### Users *(provide one)*

| Argument | Description |
|---|---|
| `--user USERNAME` | Single username to test. |
| `--users FILE` | File containing usernames, one per line. |

#### Passwords *(provide one)*

| Argument | Description |
|---|---|
| `--password PASSWORD` | Single password to test. |
| `--passwords FILE` | File containing passwords, one per line. |

#### Timing & Throttling

| Argument | Default | Description |
|---|---|---|
| `--delay SECONDS` | `0.5` | Fixed pause between each attempt. Increase to reduce noise / avoid lockouts. |
| `--jitter SECONDS` | `0.0` | Random extra delay (0 to JITTER) added on top of `--delay` each attempt. |
| `--timeout SECONDS` | `5.0` | Socket / connection timeout per attempt. |
| `--max-attempts N` | `0` (unlimited) | Stop after N total attempts across all targets. |

#### Connection Options

| Argument | Description |
|---|---|
| `--ssl` | Use TLS/AMQPS. Pair with port `5671`. |
| `--stop-on-success` | Exit immediately after the first successful login. |

---

## Examples

**Single target, single credential pair:**
```bash
python3 BunnyBrute.py --targets hosts.txt --user guest --password guest
```

**Spray credential lists against multiple targets:**
```bash
python3 BunnyBrute.py --targets hosts.txt --users users.txt --passwords passwords.txt --delay 1.0
```

**TLS connection, stop on first valid login:**
```bash
python3 BunnyBrute.py --targets hosts.txt --ports 5671 --users users.txt --passwords passwords.txt --ssl --stop-on-success
```

**Add jitter to randomize timing:**
```bash
python3 BunnyBrute.py --targets hosts.txt --ports 5672,5671 --users users.txt --passwords passwords.txt --delay 0.5 --jitter 0.3
```

**Non-default vhost, cap at 50 attempts:**
```bash
python3 BunnyBrute.py --targets hosts.txt --user admin --passwords passwords.txt --vhost myapp --max-attempts 50
```

---

## Targets File Format

One entry per line. Bare hostname/IP uses the default port (`5672`) unless overridden with `--ports`. Inline `host:port` takes priority over everything else.

```
192.168.1.10
rabbitmq.example.com
10.0.0.5:5671
10.0.0.6:5672
```

---

## Output

```
[*] Testing target 10.0.0.5:5672

[-] FAIL    10.0.0.5:5672 admin:admin
[-] FAIL    10.0.0.5:5672 admin:password
[+] SUCCESS 10.0.0.5:5672 admin:rabbit123

[*] Done. Total attempts: 3
```

| Prefix | Meaning |
|---|---|
| `[*]` | Informational |
| `[+]` | Successful login |
| `[-]` | Failed attempt |
| `[!]` | Warning / limit reached |

---

## License

MIT — see [LICENSE](LICENSE) for details.
