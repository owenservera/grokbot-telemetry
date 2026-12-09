# sandbox_telemetry_parse — 2026-12-09 06:58:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3110479 lines=6887
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6873 |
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
| `chromeBrowserPssKb` | {'int': 6873} |
| `chromeGpuPssKb` | {'int': 6873} |
| `chromeOtherPssKb` | {'int': 6873} |
| `chromeProcesses` | {'int': 6873} |
| `chromeProfiles` | {'int': 6873} |
| `chromeRendererMaxPssKb` | {'int': 6873} |
| `chromeRendererPssKb` | {'int': 6873} |
| `chromeRenderers` | {'int': 6873} |
| `chromeTabs` | {'int': 6873} |
| `chromeTabsProbedProfiles` | {'int': 6873} |
| `chromeUtilityPssKb` | {'int': 6873} |
| `desktopPssKb` | {'int': 6873} |
| `hostPssKb` | {'int': 6873} |
| `kind` | {'str': 6873} |
| `memAvailableKb` | {'int': 6873} |
| `memTotalKb` | {'int': 6873} |
| `otherPssKb` | {'int': 6873} |
| `processes` | {'int': 6873} |
| `pssFallbackProcesses` | {'int': 6873} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
