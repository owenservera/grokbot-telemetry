# sandbox_telemetry_parse — 2026-12-09 01:41:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3010094 lines=6665
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6651 |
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
| `chromeBrowserPssKb` | {'int': 6651} |
| `chromeGpuPssKb` | {'int': 6651} |
| `chromeOtherPssKb` | {'int': 6651} |
| `chromeProcesses` | {'int': 6651} |
| `chromeProfiles` | {'int': 6651} |
| `chromeRendererMaxPssKb` | {'int': 6651} |
| `chromeRendererPssKb` | {'int': 6651} |
| `chromeRenderers` | {'int': 6651} |
| `chromeTabs` | {'int': 6651} |
| `chromeTabsProbedProfiles` | {'int': 6651} |
| `chromeUtilityPssKb` | {'int': 6651} |
| `desktopPssKb` | {'int': 6651} |
| `hostPssKb` | {'int': 6651} |
| `kind` | {'str': 6651} |
| `memAvailableKb` | {'int': 6651} |
| `memTotalKb` | {'int': 6651} |
| `otherPssKb` | {'int': 6651} |
| `processes` | {'int': 6651} |
| `pssFallbackProcesses` | {'int': 6651} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
