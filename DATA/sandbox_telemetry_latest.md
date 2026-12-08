# sandbox_telemetry_parse — 2026-12-08 22:23:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2941803 lines=6514
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6500 |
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
| `chromeBrowserPssKb` | {'int': 6500} |
| `chromeGpuPssKb` | {'int': 6500} |
| `chromeOtherPssKb` | {'int': 6500} |
| `chromeProcesses` | {'int': 6500} |
| `chromeProfiles` | {'int': 6500} |
| `chromeRendererMaxPssKb` | {'int': 6500} |
| `chromeRendererPssKb` | {'int': 6500} |
| `chromeRenderers` | {'int': 6500} |
| `chromeTabs` | {'int': 6500} |
| `chromeTabsProbedProfiles` | {'int': 6500} |
| `chromeUtilityPssKb` | {'int': 6500} |
| `desktopPssKb` | {'int': 6500} |
| `hostPssKb` | {'int': 6500} |
| `kind` | {'str': 6500} |
| `memAvailableKb` | {'int': 6500} |
| `memTotalKb` | {'int': 6500} |
| `otherPssKb` | {'int': 6500} |
| `processes` | {'int': 6500} |
| `pssFallbackProcesses` | {'int': 6500} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
