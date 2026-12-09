# sandbox_telemetry_parse — 2026-12-09 02:00:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3015971 lines=6678
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6664 |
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
| `chromeBrowserPssKb` | {'int': 6664} |
| `chromeGpuPssKb` | {'int': 6664} |
| `chromeOtherPssKb` | {'int': 6664} |
| `chromeProcesses` | {'int': 6664} |
| `chromeProfiles` | {'int': 6664} |
| `chromeRendererMaxPssKb` | {'int': 6664} |
| `chromeRendererPssKb` | {'int': 6664} |
| `chromeRenderers` | {'int': 6664} |
| `chromeTabs` | {'int': 6664} |
| `chromeTabsProbedProfiles` | {'int': 6664} |
| `chromeUtilityPssKb` | {'int': 6664} |
| `desktopPssKb` | {'int': 6664} |
| `hostPssKb` | {'int': 6664} |
| `kind` | {'str': 6664} |
| `memAvailableKb` | {'int': 6664} |
| `memTotalKb` | {'int': 6664} |
| `otherPssKb` | {'int': 6664} |
| `processes` | {'int': 6664} |
| `pssFallbackProcesses` | {'int': 6664} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
