# sandbox_telemetry_parse — 2026-12-10 06:03:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3575744 lines=7917
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7901 |
| `egress_tunnel` | 11 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 7901} |
| `chromeGpuPssKb` | {'int': 7901} |
| `chromeOtherPssKb` | {'int': 7901} |
| `chromeProcesses` | {'int': 7901} |
| `chromeProfiles` | {'int': 7901} |
| `chromeRendererMaxPssKb` | {'int': 7901} |
| `chromeRendererPssKb` | {'int': 7901} |
| `chromeRenderers` | {'int': 7901} |
| `chromeTabs` | {'int': 7901} |
| `chromeTabsProbedProfiles` | {'int': 7901} |
| `chromeUtilityPssKb` | {'int': 7901} |
| `desktopPssKb` | {'int': 7901} |
| `hostPssKb` | {'int': 7901} |
| `kind` | {'str': 7901} |
| `memAvailableKb` | {'int': 7901} |
| `memTotalKb` | {'int': 7901} |
| `otherPssKb` | {'int': 7901} |
| `processes` | {'int': 7901} |
| `pssFallbackProcesses` | {'int': 7901} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
