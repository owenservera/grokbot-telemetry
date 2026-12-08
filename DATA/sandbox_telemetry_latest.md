# sandbox_telemetry_parse — 2026-12-08 23:00:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2955377 lines=6544
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6530 |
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
| `chromeBrowserPssKb` | {'int': 6530} |
| `chromeGpuPssKb` | {'int': 6530} |
| `chromeOtherPssKb` | {'int': 6530} |
| `chromeProcesses` | {'int': 6530} |
| `chromeProfiles` | {'int': 6530} |
| `chromeRendererMaxPssKb` | {'int': 6530} |
| `chromeRendererPssKb` | {'int': 6530} |
| `chromeRenderers` | {'int': 6530} |
| `chromeTabs` | {'int': 6530} |
| `chromeTabsProbedProfiles` | {'int': 6530} |
| `chromeUtilityPssKb` | {'int': 6530} |
| `desktopPssKb` | {'int': 6530} |
| `hostPssKb` | {'int': 6530} |
| `kind` | {'str': 6530} |
| `memAvailableKb` | {'int': 6530} |
| `memTotalKb` | {'int': 6530} |
| `otherPssKb` | {'int': 6530} |
| `processes` | {'int': 6530} |
| `pssFallbackProcesses` | {'int': 6530} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
