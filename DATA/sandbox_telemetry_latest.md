# sandbox_telemetry_parse — 2026-12-07 10:55:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2217864 lines=4913
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4901 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 4901} |
| `chromeGpuPssKb` | {'int': 4901} |
| `chromeOtherPssKb` | {'int': 4901} |
| `chromeProcesses` | {'int': 4901} |
| `chromeProfiles` | {'int': 4901} |
| `chromeRendererMaxPssKb` | {'int': 4901} |
| `chromeRendererPssKb` | {'int': 4901} |
| `chromeRenderers` | {'int': 4901} |
| `chromeTabs` | {'int': 4901} |
| `chromeTabsProbedProfiles` | {'int': 4901} |
| `chromeUtilityPssKb` | {'int': 4901} |
| `desktopPssKb` | {'int': 4901} |
| `hostPssKb` | {'int': 4901} |
| `kind` | {'str': 4901} |
| `memAvailableKb` | {'int': 4901} |
| `memTotalKb` | {'int': 4901} |
| `otherPssKb` | {'int': 4901} |
| `processes` | {'int': 4901} |
| `pssFallbackProcesses` | {'int': 4901} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
