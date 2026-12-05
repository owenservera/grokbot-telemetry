# sandbox_telemetry_parse — 2026-12-05 05:24:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1199888 lines=2663
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2651 |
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
| `chromeBrowserPssKb` | {'int': 2651} |
| `chromeGpuPssKb` | {'int': 2651} |
| `chromeOtherPssKb` | {'int': 2651} |
| `chromeProcesses` | {'int': 2651} |
| `chromeProfiles` | {'int': 2651} |
| `chromeRendererMaxPssKb` | {'int': 2651} |
| `chromeRendererPssKb` | {'int': 2651} |
| `chromeRenderers` | {'int': 2651} |
| `chromeTabs` | {'int': 2651} |
| `chromeTabsProbedProfiles` | {'int': 2651} |
| `chromeUtilityPssKb` | {'int': 2651} |
| `desktopPssKb` | {'int': 2651} |
| `hostPssKb` | {'int': 2651} |
| `kind` | {'str': 2651} |
| `memAvailableKb` | {'int': 2651} |
| `memTotalKb` | {'int': 2651} |
| `otherPssKb` | {'int': 2651} |
| `processes` | {'int': 2651} |
| `pssFallbackProcesses` | {'int': 2651} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
