# sandbox_telemetry_parse — 2026-12-06 01:25:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1561656 lines=3463
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3451 |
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
| `chromeBrowserPssKb` | {'int': 3451} |
| `chromeGpuPssKb` | {'int': 3451} |
| `chromeOtherPssKb` | {'int': 3451} |
| `chromeProcesses` | {'int': 3451} |
| `chromeProfiles` | {'int': 3451} |
| `chromeRendererMaxPssKb` | {'int': 3451} |
| `chromeRendererPssKb` | {'int': 3451} |
| `chromeRenderers` | {'int': 3451} |
| `chromeTabs` | {'int': 3451} |
| `chromeTabsProbedProfiles` | {'int': 3451} |
| `chromeUtilityPssKb` | {'int': 3451} |
| `desktopPssKb` | {'int': 3451} |
| `hostPssKb` | {'int': 3451} |
| `kind` | {'str': 3451} |
| `memAvailableKb` | {'int': 3451} |
| `memTotalKb` | {'int': 3451} |
| `otherPssKb` | {'int': 3451} |
| `processes` | {'int': 3451} |
| `pssFallbackProcesses` | {'int': 3451} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
