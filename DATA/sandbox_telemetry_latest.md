# sandbox_telemetry_parse — 2026-12-10 02:52:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3503839 lines=7758
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7742 |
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
| `chromeBrowserPssKb` | {'int': 7742} |
| `chromeGpuPssKb` | {'int': 7742} |
| `chromeOtherPssKb` | {'int': 7742} |
| `chromeProcesses` | {'int': 7742} |
| `chromeProfiles` | {'int': 7742} |
| `chromeRendererMaxPssKb` | {'int': 7742} |
| `chromeRendererPssKb` | {'int': 7742} |
| `chromeRenderers` | {'int': 7742} |
| `chromeTabs` | {'int': 7742} |
| `chromeTabsProbedProfiles` | {'int': 7742} |
| `chromeUtilityPssKb` | {'int': 7742} |
| `desktopPssKb` | {'int': 7742} |
| `hostPssKb` | {'int': 7742} |
| `kind` | {'str': 7742} |
| `memAvailableKb` | {'int': 7742} |
| `memTotalKb` | {'int': 7742} |
| `otherPssKb` | {'int': 7742} |
| `processes` | {'int': 7742} |
| `pssFallbackProcesses` | {'int': 7742} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
