# sandbox_telemetry_parse — 2026-12-08 08:25:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2670634 lines=5913
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5901 |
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
| `chromeBrowserPssKb` | {'int': 5901} |
| `chromeGpuPssKb` | {'int': 5901} |
| `chromeOtherPssKb` | {'int': 5901} |
| `chromeProcesses` | {'int': 5901} |
| `chromeProfiles` | {'int': 5901} |
| `chromeRendererMaxPssKb` | {'int': 5901} |
| `chromeRendererPssKb` | {'int': 5901} |
| `chromeRenderers` | {'int': 5901} |
| `chromeTabs` | {'int': 5901} |
| `chromeTabsProbedProfiles` | {'int': 5901} |
| `chromeUtilityPssKb` | {'int': 5901} |
| `desktopPssKb` | {'int': 5901} |
| `hostPssKb` | {'int': 5901} |
| `kind` | {'str': 5901} |
| `memAvailableKb` | {'int': 5901} |
| `memTotalKb` | {'int': 5901} |
| `otherPssKb` | {'int': 5901} |
| `processes` | {'int': 5901} |
| `pssFallbackProcesses` | {'int': 5901} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
