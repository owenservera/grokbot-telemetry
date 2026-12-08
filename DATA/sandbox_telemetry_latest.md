# sandbox_telemetry_parse — 2026-12-08 23:14:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2960813 lines=6556
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6542 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6542} |
| `chromeGpuPssKb` | {'int': 6542} |
| `chromeOtherPssKb` | {'int': 6542} |
| `chromeProcesses` | {'int': 6542} |
| `chromeProfiles` | {'int': 6542} |
| `chromeRendererMaxPssKb` | {'int': 6542} |
| `chromeRendererPssKb` | {'int': 6542} |
| `chromeRenderers` | {'int': 6542} |
| `chromeTabs` | {'int': 6542} |
| `chromeTabsProbedProfiles` | {'int': 6542} |
| `chromeUtilityPssKb` | {'int': 6542} |
| `desktopPssKb` | {'int': 6542} |
| `hostPssKb` | {'int': 6542} |
| `kind` | {'str': 6542} |
| `memAvailableKb` | {'int': 6542} |
| `memTotalKb` | {'int': 6542} |
| `otherPssKb` | {'int': 6542} |
| `processes` | {'int': 6542} |
| `pssFallbackProcesses` | {'int': 6542} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
