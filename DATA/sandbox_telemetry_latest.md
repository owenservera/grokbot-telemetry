# sandbox_telemetry_parse — 2026-12-08 11:57:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2743923 lines=6075
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6063 |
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
| `chromeBrowserPssKb` | {'int': 6063} |
| `chromeGpuPssKb` | {'int': 6063} |
| `chromeOtherPssKb` | {'int': 6063} |
| `chromeProcesses` | {'int': 6063} |
| `chromeProfiles` | {'int': 6063} |
| `chromeRendererMaxPssKb` | {'int': 6063} |
| `chromeRendererPssKb` | {'int': 6063} |
| `chromeRenderers` | {'int': 6063} |
| `chromeTabs` | {'int': 6063} |
| `chromeTabsProbedProfiles` | {'int': 6063} |
| `chromeUtilityPssKb` | {'int': 6063} |
| `desktopPssKb` | {'int': 6063} |
| `hostPssKb` | {'int': 6063} |
| `kind` | {'str': 6063} |
| `memAvailableKb` | {'int': 6063} |
| `memTotalKb` | {'int': 6063} |
| `otherPssKb` | {'int': 6063} |
| `processes` | {'int': 6063} |
| `pssFallbackProcesses` | {'int': 6063} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
