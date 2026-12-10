# sandbox_telemetry_parse — 2026-12-10 07:53:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3613780 lines=8001
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7985 |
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
| `chromeBrowserPssKb` | {'int': 7985} |
| `chromeGpuPssKb` | {'int': 7985} |
| `chromeOtherPssKb` | {'int': 7985} |
| `chromeProcesses` | {'int': 7985} |
| `chromeProfiles` | {'int': 7985} |
| `chromeRendererMaxPssKb` | {'int': 7985} |
| `chromeRendererPssKb` | {'int': 7985} |
| `chromeRenderers` | {'int': 7985} |
| `chromeTabs` | {'int': 7985} |
| `chromeTabsProbedProfiles` | {'int': 7985} |
| `chromeUtilityPssKb` | {'int': 7985} |
| `desktopPssKb` | {'int': 7985} |
| `hostPssKb` | {'int': 7985} |
| `kind` | {'str': 7985} |
| `memAvailableKb` | {'int': 7985} |
| `memTotalKb` | {'int': 7985} |
| `otherPssKb` | {'int': 7985} |
| `processes` | {'int': 7985} |
| `pssFallbackProcesses` | {'int': 7985} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
