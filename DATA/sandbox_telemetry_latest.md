# sandbox_telemetry_parse — 2026-12-10 20:03:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3860759 lines=8548
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8530 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8530} |
| `chromeGpuPssKb` | {'int': 8530} |
| `chromeOtherPssKb` | {'int': 8530} |
| `chromeProcesses` | {'int': 8530} |
| `chromeProfiles` | {'int': 8530} |
| `chromeRendererMaxPssKb` | {'int': 8530} |
| `chromeRendererPssKb` | {'int': 8530} |
| `chromeRenderers` | {'int': 8530} |
| `chromeTabs` | {'int': 8530} |
| `chromeTabsProbedProfiles` | {'int': 8530} |
| `chromeUtilityPssKb` | {'int': 8530} |
| `desktopPssKb` | {'int': 8530} |
| `hostPssKb` | {'int': 8530} |
| `kind` | {'str': 8530} |
| `memAvailableKb` | {'int': 8530} |
| `memTotalKb` | {'int': 8530} |
| `otherPssKb` | {'int': 8530} |
| `processes` | {'int': 8530} |
| `pssFallbackProcesses` | {'int': 8530} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
