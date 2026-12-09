# sandbox_telemetry_parse — 2026-12-09 21:08:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3390756 lines=7508
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7492 |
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
| `chromeBrowserPssKb` | {'int': 7492} |
| `chromeGpuPssKb` | {'int': 7492} |
| `chromeOtherPssKb` | {'int': 7492} |
| `chromeProcesses` | {'int': 7492} |
| `chromeProfiles` | {'int': 7492} |
| `chromeRendererMaxPssKb` | {'int': 7492} |
| `chromeRendererPssKb` | {'int': 7492} |
| `chromeRenderers` | {'int': 7492} |
| `chromeTabs` | {'int': 7492} |
| `chromeTabsProbedProfiles` | {'int': 7492} |
| `chromeUtilityPssKb` | {'int': 7492} |
| `desktopPssKb` | {'int': 7492} |
| `hostPssKb` | {'int': 7492} |
| `kind` | {'str': 7492} |
| `memAvailableKb` | {'int': 7492} |
| `memTotalKb` | {'int': 7492} |
| `otherPssKb` | {'int': 7492} |
| `processes` | {'int': 7492} |
| `pssFallbackProcesses` | {'int': 7492} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
