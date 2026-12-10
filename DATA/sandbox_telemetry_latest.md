# sandbox_telemetry_parse — 2026-12-10 22:36:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3913750 lines=8665
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8647 |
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
| `chromeBrowserPssKb` | {'int': 8647} |
| `chromeGpuPssKb` | {'int': 8647} |
| `chromeOtherPssKb` | {'int': 8647} |
| `chromeProcesses` | {'int': 8647} |
| `chromeProfiles` | {'int': 8647} |
| `chromeRendererMaxPssKb` | {'int': 8647} |
| `chromeRendererPssKb` | {'int': 8647} |
| `chromeRenderers` | {'int': 8647} |
| `chromeTabs` | {'int': 8647} |
| `chromeTabsProbedProfiles` | {'int': 8647} |
| `chromeUtilityPssKb` | {'int': 8647} |
| `desktopPssKb` | {'int': 8647} |
| `hostPssKb` | {'int': 8647} |
| `kind` | {'str': 8647} |
| `memAvailableKb` | {'int': 8647} |
| `memTotalKb` | {'int': 8647} |
| `otherPssKb` | {'int': 8647} |
| `processes` | {'int': 8647} |
| `pssFallbackProcesses` | {'int': 8647} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
