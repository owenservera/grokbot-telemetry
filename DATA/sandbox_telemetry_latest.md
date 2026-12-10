# sandbox_telemetry_parse — 2026-12-10 18:23:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3825886 lines=8471
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8453 |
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
| `chromeBrowserPssKb` | {'int': 8453} |
| `chromeGpuPssKb` | {'int': 8453} |
| `chromeOtherPssKb` | {'int': 8453} |
| `chromeProcesses` | {'int': 8453} |
| `chromeProfiles` | {'int': 8453} |
| `chromeRendererMaxPssKb` | {'int': 8453} |
| `chromeRendererPssKb` | {'int': 8453} |
| `chromeRenderers` | {'int': 8453} |
| `chromeTabs` | {'int': 8453} |
| `chromeTabsProbedProfiles` | {'int': 8453} |
| `chromeUtilityPssKb` | {'int': 8453} |
| `desktopPssKb` | {'int': 8453} |
| `hostPssKb` | {'int': 8453} |
| `kind` | {'str': 8453} |
| `memAvailableKb` | {'int': 8453} |
| `memTotalKb` | {'int': 8453} |
| `otherPssKb` | {'int': 8453} |
| `processes` | {'int': 8453} |
| `pssFallbackProcesses` | {'int': 8453} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
