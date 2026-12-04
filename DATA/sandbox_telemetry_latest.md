# sandbox_telemetry_parse — 2026-12-04 19:32:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1022180 lines=2270
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2258 |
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
| `chromeBrowserPssKb` | {'int': 2258} |
| `chromeGpuPssKb` | {'int': 2258} |
| `chromeOtherPssKb` | {'int': 2258} |
| `chromeProcesses` | {'int': 2258} |
| `chromeProfiles` | {'int': 2258} |
| `chromeRendererMaxPssKb` | {'int': 2258} |
| `chromeRendererPssKb` | {'int': 2258} |
| `chromeRenderers` | {'int': 2258} |
| `chromeTabs` | {'int': 2258} |
| `chromeTabsProbedProfiles` | {'int': 2258} |
| `chromeUtilityPssKb` | {'int': 2258} |
| `desktopPssKb` | {'int': 2258} |
| `hostPssKb` | {'int': 2258} |
| `kind` | {'str': 2258} |
| `memAvailableKb` | {'int': 2258} |
| `memTotalKb` | {'int': 2258} |
| `otherPssKb` | {'int': 2258} |
| `processes` | {'int': 2258} |
| `pssFallbackProcesses` | {'int': 2258} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
