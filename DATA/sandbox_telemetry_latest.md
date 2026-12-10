# sandbox_telemetry_parse — 2026-12-10 13:42:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3730179 lines=8258
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8242 |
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
| `chromeBrowserPssKb` | {'int': 8242} |
| `chromeGpuPssKb` | {'int': 8242} |
| `chromeOtherPssKb` | {'int': 8242} |
| `chromeProcesses` | {'int': 8242} |
| `chromeProfiles` | {'int': 8242} |
| `chromeRendererMaxPssKb` | {'int': 8242} |
| `chromeRendererPssKb` | {'int': 8242} |
| `chromeRenderers` | {'int': 8242} |
| `chromeTabs` | {'int': 8242} |
| `chromeTabsProbedProfiles` | {'int': 8242} |
| `chromeUtilityPssKb` | {'int': 8242} |
| `desktopPssKb` | {'int': 8242} |
| `hostPssKb` | {'int': 8242} |
| `kind` | {'str': 8242} |
| `memAvailableKb` | {'int': 8242} |
| `memTotalKb` | {'int': 8242} |
| `otherPssKb` | {'int': 8242} |
| `processes` | {'int': 8242} |
| `pssFallbackProcesses` | {'int': 8242} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
