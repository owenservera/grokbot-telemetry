# sandbox_telemetry_parse — 2026-12-07 12:27:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2253185 lines=4991
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4979 |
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
| `chromeBrowserPssKb` | {'int': 4979} |
| `chromeGpuPssKb` | {'int': 4979} |
| `chromeOtherPssKb` | {'int': 4979} |
| `chromeProcesses` | {'int': 4979} |
| `chromeProfiles` | {'int': 4979} |
| `chromeRendererMaxPssKb` | {'int': 4979} |
| `chromeRendererPssKb` | {'int': 4979} |
| `chromeRenderers` | {'int': 4979} |
| `chromeTabs` | {'int': 4979} |
| `chromeTabsProbedProfiles` | {'int': 4979} |
| `chromeUtilityPssKb` | {'int': 4979} |
| `desktopPssKb` | {'int': 4979} |
| `hostPssKb` | {'int': 4979} |
| `kind` | {'str': 4979} |
| `memAvailableKb` | {'int': 4979} |
| `memTotalKb` | {'int': 4979} |
| `otherPssKb` | {'int': 4979} |
| `processes` | {'int': 4979} |
| `pssFallbackProcesses` | {'int': 4979} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
