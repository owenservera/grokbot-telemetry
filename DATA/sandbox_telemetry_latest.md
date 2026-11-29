# sandbox_telemetry_parse — 2026-11-29 01:16:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1145377 lines=2538
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2530 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2530} |
| `chromeGpuPssKb` | {'int': 2530} |
| `chromeOtherPssKb` | {'int': 2530} |
| `chromeProcesses` | {'int': 2530} |
| `chromeProfiles` | {'int': 2530} |
| `chromeRendererMaxPssKb` | {'int': 2530} |
| `chromeRendererPssKb` | {'int': 2530} |
| `chromeRenderers` | {'int': 2530} |
| `chromeTabs` | {'int': 2530} |
| `chromeTabsProbedProfiles` | {'int': 2530} |
| `chromeUtilityPssKb` | {'int': 2530} |
| `desktopPssKb` | {'int': 2530} |
| `hostPssKb` | {'int': 2530} |
| `kind` | {'str': 2530} |
| `memAvailableKb` | {'int': 2530} |
| `memTotalKb` | {'int': 2530} |
| `otherPssKb` | {'int': 2530} |
| `processes` | {'int': 2530} |
| `pssFallbackProcesses` | {'int': 2530} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
