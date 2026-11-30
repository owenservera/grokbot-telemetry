# sandbox_telemetry_parse — 2026-11-30 04:23:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1701511 lines=3767
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3759 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 3759} |
| `chromeGpuPssKb` | {'int': 3759} |
| `chromeOtherPssKb` | {'int': 3759} |
| `chromeProcesses` | {'int': 3759} |
| `chromeProfiles` | {'int': 3759} |
| `chromeRendererMaxPssKb` | {'int': 3759} |
| `chromeRendererPssKb` | {'int': 3759} |
| `chromeRenderers` | {'int': 3759} |
| `chromeTabs` | {'int': 3759} |
| `chromeTabsProbedProfiles` | {'int': 3759} |
| `chromeUtilityPssKb` | {'int': 3759} |
| `desktopPssKb` | {'int': 3759} |
| `hostPssKb` | {'int': 3759} |
| `kind` | {'str': 3759} |
| `memAvailableKb` | {'int': 3759} |
| `memTotalKb` | {'int': 3759} |
| `otherPssKb` | {'int': 3759} |
| `processes` | {'int': 3759} |
| `pssFallbackProcesses` | {'int': 3759} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
