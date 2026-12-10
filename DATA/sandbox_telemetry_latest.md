# sandbox_telemetry_parse — 2026-12-10 21:13:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3887482 lines=8607
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8589 |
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
| `chromeBrowserPssKb` | {'int': 8589} |
| `chromeGpuPssKb` | {'int': 8589} |
| `chromeOtherPssKb` | {'int': 8589} |
| `chromeProcesses` | {'int': 8589} |
| `chromeProfiles` | {'int': 8589} |
| `chromeRendererMaxPssKb` | {'int': 8589} |
| `chromeRendererPssKb` | {'int': 8589} |
| `chromeRenderers` | {'int': 8589} |
| `chromeTabs` | {'int': 8589} |
| `chromeTabsProbedProfiles` | {'int': 8589} |
| `chromeUtilityPssKb` | {'int': 8589} |
| `desktopPssKb` | {'int': 8589} |
| `hostPssKb` | {'int': 8589} |
| `kind` | {'str': 8589} |
| `memAvailableKb` | {'int': 8589} |
| `memTotalKb` | {'int': 8589} |
| `otherPssKb` | {'int': 8589} |
| `processes` | {'int': 8589} |
| `pssFallbackProcesses` | {'int': 8589} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
