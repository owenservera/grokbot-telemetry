# sandbox_telemetry_parse — 2026-12-08 18:03:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2859002 lines=6331
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6317 |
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
| `chromeBrowserPssKb` | {'int': 6317} |
| `chromeGpuPssKb` | {'int': 6317} |
| `chromeOtherPssKb` | {'int': 6317} |
| `chromeProcesses` | {'int': 6317} |
| `chromeProfiles` | {'int': 6317} |
| `chromeRendererMaxPssKb` | {'int': 6317} |
| `chromeRendererPssKb` | {'int': 6317} |
| `chromeRenderers` | {'int': 6317} |
| `chromeTabs` | {'int': 6317} |
| `chromeTabsProbedProfiles` | {'int': 6317} |
| `chromeUtilityPssKb` | {'int': 6317} |
| `desktopPssKb` | {'int': 6317} |
| `hostPssKb` | {'int': 6317} |
| `kind` | {'str': 6317} |
| `memAvailableKb` | {'int': 6317} |
| `memTotalKb` | {'int': 6317} |
| `otherPssKb` | {'int': 6317} |
| `processes` | {'int': 6317} |
| `pssFallbackProcesses` | {'int': 6317} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
