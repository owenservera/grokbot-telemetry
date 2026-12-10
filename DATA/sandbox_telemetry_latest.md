# sandbox_telemetry_parse — 2026-12-10 07:17:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3601552 lines=7974
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7958 |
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
| `chromeBrowserPssKb` | {'int': 7958} |
| `chromeGpuPssKb` | {'int': 7958} |
| `chromeOtherPssKb` | {'int': 7958} |
| `chromeProcesses` | {'int': 7958} |
| `chromeProfiles` | {'int': 7958} |
| `chromeRendererMaxPssKb` | {'int': 7958} |
| `chromeRendererPssKb` | {'int': 7958} |
| `chromeRenderers` | {'int': 7958} |
| `chromeTabs` | {'int': 7958} |
| `chromeTabsProbedProfiles` | {'int': 7958} |
| `chromeUtilityPssKb` | {'int': 7958} |
| `desktopPssKb` | {'int': 7958} |
| `hostPssKb` | {'int': 7958} |
| `kind` | {'str': 7958} |
| `memAvailableKb` | {'int': 7958} |
| `memTotalKb` | {'int': 7958} |
| `otherPssKb` | {'int': 7958} |
| `processes` | {'int': 7958} |
| `pssFallbackProcesses` | {'int': 7958} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
