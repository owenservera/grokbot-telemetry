# sandbox_telemetry_parse — 2026-12-03 07:14:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=318772 lines=713
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 703 |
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
| `chromeBrowserPssKb` | {'int': 703} |
| `chromeGpuPssKb` | {'int': 703} |
| `chromeOtherPssKb` | {'int': 703} |
| `chromeProcesses` | {'int': 703} |
| `chromeProfiles` | {'int': 703} |
| `chromeRendererMaxPssKb` | {'int': 703} |
| `chromeRendererPssKb` | {'int': 703} |
| `chromeRenderers` | {'int': 703} |
| `chromeTabs` | {'int': 703} |
| `chromeTabsProbedProfiles` | {'int': 703} |
| `chromeUtilityPssKb` | {'int': 703} |
| `desktopPssKb` | {'int': 703} |
| `hostPssKb` | {'int': 703} |
| `kind` | {'str': 703} |
| `memAvailableKb` | {'int': 703} |
| `memTotalKb` | {'int': 703} |
| `otherPssKb` | {'int': 703} |
| `processes` | {'int': 703} |
| `pssFallbackProcesses` | {'int': 703} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
