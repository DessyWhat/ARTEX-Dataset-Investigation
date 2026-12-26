# Lab 01 — Mizan Chain (ARTeX)

Working notes from the ARTeX lab — a simulated/ fabricated dataset (`air-ds-2026-001-artex-mizan-chain`)
set in the fictional **Mizan Chain** corporate environment. Queries and their results as run against
the data; the same queries are saved in [`../analysis/kql/`](../analysis/kql/).

## Machines on the network

**Linux**

| Host | Role (observed/inferred) |
|------|--------------------------|
| `lnx01` | Linux host |
| `egress01` | Egress / outbound host |
| `k8s01` | Kubernetes node |
| `k8s02` | Kubernetes node |

**Windows** — domain `corp.mizanchain.com`

| Host | Role (observed/inferred) |
|------|--------------------------|
| `dc01.corp.mizanchain.com` | Domain controller |
| `ca01.corp.mizanchain.com` | Certificate authority |
| `fs01.corp.mizanchain.com` | File server |
| `web01.corp.mizanchain.com` | Web server |
| `ws01`–`ws07.corp.mizanchain.com` | Workstations |

## Finding — user accounts created

Query ([`01-created-users.kql`](../analysis/kql/01-created-users.kql)):

```kql
IdentityDirectoryEvents
| where ActionType contains "User Account Created"
```

Accounts created:

- `o.haddad`
- `l.mansour`

## Finding — logon activity from the new accounts

Count of logons ([`02-login-count.kql`](../analysis/kql/02-login-count.kql)):

```kql
DeviceLogonEvents
| where AccountName contains "o.haddad" or AccountName contains "l.mansour"
| summarize count()
```

**Result: 68 logons.**

Distinct devices logged into ([`03-devices-logged-into.kql`](../analysis/kql/03-devices-logged-into.kql)):

```kql
DeviceLogonEvents
| where AccountName contains "o.haddad" or AccountName contains "l.mansour"
| distinct DeviceName
```

Devices:

- `ws07.corp.mizanchain.com`
- `dc01.corp.mizanchain.com`
- `ws06.corp.mizanchain.com`
- `fs01.corp.mizanchain.com`

## Finding — Teams / collaboration activity

Query ([`04-teams-chat.kql`](../analysis/kql/04-teams-chat.kql)):

```kql
OfficeActivity
| find "l.mansour"
```

A new user was added to the **Mizan Chain Teams chat**.

## Indicators

| Account | Source IP |
|---------|-----------|
| `o.haddad` | `10.10.2.15` |
| `l.mansour` | `10.10.2.16` |

## Open questions

- Why do two newly created accounts reach the domain controller and file server, not just workstations?
- Are the 68 logons spread evenly, or clustered (which would suggest automation)?
- What else `find "l.mansour"` surfaces across `OfficeActivity` beyond the Teams add?
