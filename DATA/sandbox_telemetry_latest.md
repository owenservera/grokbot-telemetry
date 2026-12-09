# sandbox_telemetry_parse — 2026-12-09 04:23:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3058924 lines=6773
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6759 |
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
| `chromeBrowserPssKb` | {'int': 6759} |
| `chromeGpuPssKb` | {'int': 6759} |
| `chromeOtherPssKb` | {'int': 6759} |
| `chromeProcesses` | {'int': 6759} |
| `chromeProfiles` | {'int': 6759} |
| `chromeRendererMaxPssKb` | {'int': 6759} |
| `chromeRendererPssKb` | {'int': 6759} |
| `chromeRenderers` | {'int': 6759} |
| `chromeTabs` | {'int': 6759} |
| `chromeTabsProbedProfiles` | {'int': 6759} |
| `chromeUtilityPssKb` | {'int': 6759} |
| `desktopPssKb` | {'int': 6759} |
| `hostPssKb` | {'int': 6759} |
| `kind` | {'str': 6759} |
| `memAvailableKb` | {'int': 6759} |
| `memTotalKb` | {'int': 6759} |
| `otherPssKb` | {'int': 6759} |
| `processes` | {'int': 6759} |
| `pssFallbackProcesses` | {'int': 6759} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
