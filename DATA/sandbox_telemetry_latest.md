# sandbox_telemetry_parse — 2026-12-08 22:15:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2938632 lines=6507
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6493 |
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
| `chromeBrowserPssKb` | {'int': 6493} |
| `chromeGpuPssKb` | {'int': 6493} |
| `chromeOtherPssKb` | {'int': 6493} |
| `chromeProcesses` | {'int': 6493} |
| `chromeProfiles` | {'int': 6493} |
| `chromeRendererMaxPssKb` | {'int': 6493} |
| `chromeRendererPssKb` | {'int': 6493} |
| `chromeRenderers` | {'int': 6493} |
| `chromeTabs` | {'int': 6493} |
| `chromeTabsProbedProfiles` | {'int': 6493} |
| `chromeUtilityPssKb` | {'int': 6493} |
| `desktopPssKb` | {'int': 6493} |
| `hostPssKb` | {'int': 6493} |
| `kind` | {'str': 6493} |
| `memAvailableKb` | {'int': 6493} |
| `memTotalKb` | {'int': 6493} |
| `otherPssKb` | {'int': 6493} |
| `processes` | {'int': 6493} |
| `pssFallbackProcesses` | {'int': 6493} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
