# sandbox_telemetry_parse — 2026-12-10 10:51:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3673109 lines=8132
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8116 |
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
| `chromeBrowserPssKb` | {'int': 8116} |
| `chromeGpuPssKb` | {'int': 8116} |
| `chromeOtherPssKb` | {'int': 8116} |
| `chromeProcesses` | {'int': 8116} |
| `chromeProfiles` | {'int': 8116} |
| `chromeRendererMaxPssKb` | {'int': 8116} |
| `chromeRendererPssKb` | {'int': 8116} |
| `chromeRenderers` | {'int': 8116} |
| `chromeTabs` | {'int': 8116} |
| `chromeTabsProbedProfiles` | {'int': 8116} |
| `chromeUtilityPssKb` | {'int': 8116} |
| `desktopPssKb` | {'int': 8116} |
| `hostPssKb` | {'int': 8116} |
| `kind` | {'str': 8116} |
| `memAvailableKb` | {'int': 8116} |
| `memTotalKb` | {'int': 8116} |
| `otherPssKb` | {'int': 8116} |
| `processes` | {'int': 8116} |
| `pssFallbackProcesses` | {'int': 8116} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
