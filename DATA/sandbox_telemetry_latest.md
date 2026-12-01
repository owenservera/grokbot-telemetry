# sandbox_telemetry_parse — 2026-12-01 22:59:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2502678 lines=5540
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5530 |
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
| `chromeBrowserPssKb` | {'int': 5530} |
| `chromeGpuPssKb` | {'int': 5530} |
| `chromeOtherPssKb` | {'int': 5530} |
| `chromeProcesses` | {'int': 5530} |
| `chromeProfiles` | {'int': 5530} |
| `chromeRendererMaxPssKb` | {'int': 5530} |
| `chromeRendererPssKb` | {'int': 5530} |
| `chromeRenderers` | {'int': 5530} |
| `chromeTabs` | {'int': 5530} |
| `chromeTabsProbedProfiles` | {'int': 5530} |
| `chromeUtilityPssKb` | {'int': 5530} |
| `desktopPssKb` | {'int': 5530} |
| `hostPssKb` | {'int': 5530} |
| `kind` | {'str': 5530} |
| `memAvailableKb` | {'int': 5530} |
| `memTotalKb` | {'int': 5530} |
| `otherPssKb` | {'int': 5530} |
| `processes` | {'int': 5530} |
| `pssFallbackProcesses` | {'int': 5530} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
