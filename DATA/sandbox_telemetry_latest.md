# sandbox_telemetry_parse — 2026-12-09 08:24:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3138962 lines=6950
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6936 |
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
| `chromeBrowserPssKb` | {'int': 6936} |
| `chromeGpuPssKb` | {'int': 6936} |
| `chromeOtherPssKb` | {'int': 6936} |
| `chromeProcesses` | {'int': 6936} |
| `chromeProfiles` | {'int': 6936} |
| `chromeRendererMaxPssKb` | {'int': 6936} |
| `chromeRendererPssKb` | {'int': 6936} |
| `chromeRenderers` | {'int': 6936} |
| `chromeTabs` | {'int': 6936} |
| `chromeTabsProbedProfiles` | {'int': 6936} |
| `chromeUtilityPssKb` | {'int': 6936} |
| `desktopPssKb` | {'int': 6936} |
| `hostPssKb` | {'int': 6936} |
| `kind` | {'str': 6936} |
| `memAvailableKb` | {'int': 6936} |
| `memTotalKb` | {'int': 6936} |
| `otherPssKb` | {'int': 6936} |
| `processes` | {'int': 6936} |
| `pssFallbackProcesses` | {'int': 6936} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
