# sandbox_telemetry_parse — 2026-12-06 20:37:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1930819 lines=4279
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4267 |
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
| `chromeBrowserPssKb` | {'int': 4267} |
| `chromeGpuPssKb` | {'int': 4267} |
| `chromeOtherPssKb` | {'int': 4267} |
| `chromeProcesses` | {'int': 4267} |
| `chromeProfiles` | {'int': 4267} |
| `chromeRendererMaxPssKb` | {'int': 4267} |
| `chromeRendererPssKb` | {'int': 4267} |
| `chromeRenderers` | {'int': 4267} |
| `chromeTabs` | {'int': 4267} |
| `chromeTabsProbedProfiles` | {'int': 4267} |
| `chromeUtilityPssKb` | {'int': 4267} |
| `desktopPssKb` | {'int': 4267} |
| `hostPssKb` | {'int': 4267} |
| `kind` | {'str': 4267} |
| `memAvailableKb` | {'int': 4267} |
| `memTotalKb` | {'int': 4267} |
| `otherPssKb` | {'int': 4267} |
| `processes` | {'int': 4267} |
| `pssFallbackProcesses` | {'int': 4267} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
