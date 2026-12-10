# sandbox_telemetry_parse — 2026-12-10 23:26:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3929601 lines=8700
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8682 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8682} |
| `chromeGpuPssKb` | {'int': 8682} |
| `chromeOtherPssKb` | {'int': 8682} |
| `chromeProcesses` | {'int': 8682} |
| `chromeProfiles` | {'int': 8682} |
| `chromeRendererMaxPssKb` | {'int': 8682} |
| `chromeRendererPssKb` | {'int': 8682} |
| `chromeRenderers` | {'int': 8682} |
| `chromeTabs` | {'int': 8682} |
| `chromeTabsProbedProfiles` | {'int': 8682} |
| `chromeUtilityPssKb` | {'int': 8682} |
| `desktopPssKb` | {'int': 8682} |
| `hostPssKb` | {'int': 8682} |
| `kind` | {'str': 8682} |
| `memAvailableKb` | {'int': 8682} |
| `memTotalKb` | {'int': 8682} |
| `otherPssKb` | {'int': 8682} |
| `processes` | {'int': 8682} |
| `pssFallbackProcesses` | {'int': 8682} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
