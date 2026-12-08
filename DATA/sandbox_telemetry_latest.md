# sandbox_telemetry_parse — 2026-12-09 00:48:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2989749 lines=6620
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6606 |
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
| `chromeBrowserPssKb` | {'int': 6606} |
| `chromeGpuPssKb` | {'int': 6606} |
| `chromeOtherPssKb` | {'int': 6606} |
| `chromeProcesses` | {'int': 6606} |
| `chromeProfiles` | {'int': 6606} |
| `chromeRendererMaxPssKb` | {'int': 6606} |
| `chromeRendererPssKb` | {'int': 6606} |
| `chromeRenderers` | {'int': 6606} |
| `chromeTabs` | {'int': 6606} |
| `chromeTabsProbedProfiles` | {'int': 6606} |
| `chromeUtilityPssKb` | {'int': 6606} |
| `desktopPssKb` | {'int': 6606} |
| `hostPssKb` | {'int': 6606} |
| `kind` | {'str': 6606} |
| `memAvailableKb` | {'int': 6606} |
| `memTotalKb` | {'int': 6606} |
| `otherPssKb` | {'int': 6606} |
| `processes` | {'int': 6606} |
| `pssFallbackProcesses` | {'int': 6606} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
