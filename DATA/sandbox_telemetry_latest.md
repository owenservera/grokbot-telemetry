# sandbox_telemetry_parse — 2026-12-11 01:23:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3968554 lines=8786
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8768 |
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
| `chromeBrowserPssKb` | {'int': 8768} |
| `chromeGpuPssKb` | {'int': 8768} |
| `chromeOtherPssKb` | {'int': 8768} |
| `chromeProcesses` | {'int': 8768} |
| `chromeProfiles` | {'int': 8768} |
| `chromeRendererMaxPssKb` | {'int': 8768} |
| `chromeRendererPssKb` | {'int': 8768} |
| `chromeRenderers` | {'int': 8768} |
| `chromeTabs` | {'int': 8768} |
| `chromeTabsProbedProfiles` | {'int': 8768} |
| `chromeUtilityPssKb` | {'int': 8768} |
| `desktopPssKb` | {'int': 8768} |
| `hostPssKb` | {'int': 8768} |
| `kind` | {'str': 8768} |
| `memAvailableKb` | {'int': 8768} |
| `memTotalKb` | {'int': 8768} |
| `otherPssKb` | {'int': 8768} |
| `processes` | {'int': 8768} |
| `pssFallbackProcesses` | {'int': 8768} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
