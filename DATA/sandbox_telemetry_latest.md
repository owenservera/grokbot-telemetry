# sandbox_telemetry_parse — 2026-12-08 03:32:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2566108 lines=5682
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5670 |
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
| `chromeBrowserPssKb` | {'int': 5670} |
| `chromeGpuPssKb` | {'int': 5670} |
| `chromeOtherPssKb` | {'int': 5670} |
| `chromeProcesses` | {'int': 5670} |
| `chromeProfiles` | {'int': 5670} |
| `chromeRendererMaxPssKb` | {'int': 5670} |
| `chromeRendererPssKb` | {'int': 5670} |
| `chromeRenderers` | {'int': 5670} |
| `chromeTabs` | {'int': 5670} |
| `chromeTabsProbedProfiles` | {'int': 5670} |
| `chromeUtilityPssKb` | {'int': 5670} |
| `desktopPssKb` | {'int': 5670} |
| `hostPssKb` | {'int': 5670} |
| `kind` | {'str': 5670} |
| `memAvailableKb` | {'int': 5670} |
| `memTotalKb` | {'int': 5670} |
| `otherPssKb` | {'int': 5670} |
| `processes` | {'int': 5670} |
| `pssFallbackProcesses` | {'int': 5670} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
