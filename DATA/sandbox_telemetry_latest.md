# sandbox_telemetry_parse — 2026-12-02 04:08:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2606232 lines=5769
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5759 |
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
| `chromeBrowserPssKb` | {'int': 5759} |
| `chromeGpuPssKb` | {'int': 5759} |
| `chromeOtherPssKb` | {'int': 5759} |
| `chromeProcesses` | {'int': 5759} |
| `chromeProfiles` | {'int': 5759} |
| `chromeRendererMaxPssKb` | {'int': 5759} |
| `chromeRendererPssKb` | {'int': 5759} |
| `chromeRenderers` | {'int': 5759} |
| `chromeTabs` | {'int': 5759} |
| `chromeTabsProbedProfiles` | {'int': 5759} |
| `chromeUtilityPssKb` | {'int': 5759} |
| `desktopPssKb` | {'int': 5759} |
| `hostPssKb` | {'int': 5759} |
| `kind` | {'str': 5759} |
| `memAvailableKb` | {'int': 5759} |
| `memTotalKb` | {'int': 5759} |
| `otherPssKb` | {'int': 5759} |
| `processes` | {'int': 5759} |
| `pssFallbackProcesses` | {'int': 5759} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
