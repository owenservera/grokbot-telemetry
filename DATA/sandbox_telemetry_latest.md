# sandbox_telemetry_parse — 2026-12-06 15:30:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1824000 lines=4043
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4031 |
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
| `chromeBrowserPssKb` | {'int': 4031} |
| `chromeGpuPssKb` | {'int': 4031} |
| `chromeOtherPssKb` | {'int': 4031} |
| `chromeProcesses` | {'int': 4031} |
| `chromeProfiles` | {'int': 4031} |
| `chromeRendererMaxPssKb` | {'int': 4031} |
| `chromeRendererPssKb` | {'int': 4031} |
| `chromeRenderers` | {'int': 4031} |
| `chromeTabs` | {'int': 4031} |
| `chromeTabsProbedProfiles` | {'int': 4031} |
| `chromeUtilityPssKb` | {'int': 4031} |
| `desktopPssKb` | {'int': 4031} |
| `hostPssKb` | {'int': 4031} |
| `kind` | {'str': 4031} |
| `memAvailableKb` | {'int': 4031} |
| `memTotalKb` | {'int': 4031} |
| `otherPssKb` | {'int': 4031} |
| `processes` | {'int': 4031} |
| `pssFallbackProcesses` | {'int': 4031} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
