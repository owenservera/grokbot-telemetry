# sandbox_telemetry_parse — 2026-12-04 02:30:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=692832 lines=1540
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1530 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 1530} |
| `chromeGpuPssKb` | {'int': 1530} |
| `chromeOtherPssKb` | {'int': 1530} |
| `chromeProcesses` | {'int': 1530} |
| `chromeProfiles` | {'int': 1530} |
| `chromeRendererMaxPssKb` | {'int': 1530} |
| `chromeRendererPssKb` | {'int': 1530} |
| `chromeRenderers` | {'int': 1530} |
| `chromeTabs` | {'int': 1530} |
| `chromeTabsProbedProfiles` | {'int': 1530} |
| `chromeUtilityPssKb` | {'int': 1530} |
| `desktopPssKb` | {'int': 1530} |
| `hostPssKb` | {'int': 1530} |
| `kind` | {'str': 1530} |
| `memAvailableKb` | {'int': 1530} |
| `memTotalKb` | {'int': 1530} |
| `otherPssKb` | {'int': 1530} |
| `processes` | {'int': 1530} |
| `pssFallbackProcesses` | {'int': 1530} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
