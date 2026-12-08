# sandbox_telemetry_parse — 2026-12-08 21:37:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2925050 lines=6477
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6463 |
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
| `chromeBrowserPssKb` | {'int': 6463} |
| `chromeGpuPssKb` | {'int': 6463} |
| `chromeOtherPssKb` | {'int': 6463} |
| `chromeProcesses` | {'int': 6463} |
| `chromeProfiles` | {'int': 6463} |
| `chromeRendererMaxPssKb` | {'int': 6463} |
| `chromeRendererPssKb` | {'int': 6463} |
| `chromeRenderers` | {'int': 6463} |
| `chromeTabs` | {'int': 6463} |
| `chromeTabsProbedProfiles` | {'int': 6463} |
| `chromeUtilityPssKb` | {'int': 6463} |
| `desktopPssKb` | {'int': 6463} |
| `hostPssKb` | {'int': 6463} |
| `kind` | {'str': 6463} |
| `memAvailableKb` | {'int': 6463} |
| `memTotalKb` | {'int': 6463} |
| `otherPssKb` | {'int': 6463} |
| `processes` | {'int': 6463} |
| `pssFallbackProcesses` | {'int': 6463} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
