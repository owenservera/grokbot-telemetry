# sandbox_telemetry_parse — 2026-12-09 23:58:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3444592 lines=7627
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7611 |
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
| `chromeBrowserPssKb` | {'int': 7611} |
| `chromeGpuPssKb` | {'int': 7611} |
| `chromeOtherPssKb` | {'int': 7611} |
| `chromeProcesses` | {'int': 7611} |
| `chromeProfiles` | {'int': 7611} |
| `chromeRendererMaxPssKb` | {'int': 7611} |
| `chromeRendererPssKb` | {'int': 7611} |
| `chromeRenderers` | {'int': 7611} |
| `chromeTabs` | {'int': 7611} |
| `chromeTabsProbedProfiles` | {'int': 7611} |
| `chromeUtilityPssKb` | {'int': 7611} |
| `desktopPssKb` | {'int': 7611} |
| `hostPssKb` | {'int': 7611} |
| `kind` | {'str': 7611} |
| `memAvailableKb` | {'int': 7611} |
| `memTotalKb` | {'int': 7611} |
| `otherPssKb` | {'int': 7611} |
| `processes` | {'int': 7611} |
| `pssFallbackProcesses` | {'int': 7611} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
