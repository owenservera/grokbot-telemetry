# sandbox_telemetry_parse — 2026-12-07 01:12:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2019507 lines=4475
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4463 |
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
| `chromeBrowserPssKb` | {'int': 4463} |
| `chromeGpuPssKb` | {'int': 4463} |
| `chromeOtherPssKb` | {'int': 4463} |
| `chromeProcesses` | {'int': 4463} |
| `chromeProfiles` | {'int': 4463} |
| `chromeRendererMaxPssKb` | {'int': 4463} |
| `chromeRendererPssKb` | {'int': 4463} |
| `chromeRenderers` | {'int': 4463} |
| `chromeTabs` | {'int': 4463} |
| `chromeTabsProbedProfiles` | {'int': 4463} |
| `chromeUtilityPssKb` | {'int': 4463} |
| `desktopPssKb` | {'int': 4463} |
| `hostPssKb` | {'int': 4463} |
| `kind` | {'str': 4463} |
| `memAvailableKb` | {'int': 4463} |
| `memTotalKb` | {'int': 4463} |
| `otherPssKb` | {'int': 4463} |
| `processes` | {'int': 4463} |
| `pssFallbackProcesses` | {'int': 4463} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
