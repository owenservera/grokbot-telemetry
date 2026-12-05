# sandbox_telemetry_parse — 2026-12-05 08:21:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1248717 lines=2771
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2759 |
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
| `chromeBrowserPssKb` | {'int': 2759} |
| `chromeGpuPssKb` | {'int': 2759} |
| `chromeOtherPssKb` | {'int': 2759} |
| `chromeProcesses` | {'int': 2759} |
| `chromeProfiles` | {'int': 2759} |
| `chromeRendererMaxPssKb` | {'int': 2759} |
| `chromeRendererPssKb` | {'int': 2759} |
| `chromeRenderers` | {'int': 2759} |
| `chromeTabs` | {'int': 2759} |
| `chromeTabsProbedProfiles` | {'int': 2759} |
| `chromeUtilityPssKb` | {'int': 2759} |
| `desktopPssKb` | {'int': 2759} |
| `hostPssKb` | {'int': 2759} |
| `kind` | {'str': 2759} |
| `memAvailableKb` | {'int': 2759} |
| `memTotalKb` | {'int': 2759} |
| `otherPssKb` | {'int': 2759} |
| `processes` | {'int': 2759} |
| `pssFallbackProcesses` | {'int': 2759} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
