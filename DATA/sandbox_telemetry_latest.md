# sandbox_telemetry_parse — 2026-12-08 08:55:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2678323 lines=5930
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5918 |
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
| `chromeBrowserPssKb` | {'int': 5918} |
| `chromeGpuPssKb` | {'int': 5918} |
| `chromeOtherPssKb` | {'int': 5918} |
| `chromeProcesses` | {'int': 5918} |
| `chromeProfiles` | {'int': 5918} |
| `chromeRendererMaxPssKb` | {'int': 5918} |
| `chromeRendererPssKb` | {'int': 5918} |
| `chromeRenderers` | {'int': 5918} |
| `chromeTabs` | {'int': 5918} |
| `chromeTabsProbedProfiles` | {'int': 5918} |
| `chromeUtilityPssKb` | {'int': 5918} |
| `desktopPssKb` | {'int': 5918} |
| `hostPssKb` | {'int': 5918} |
| `kind` | {'str': 5918} |
| `memAvailableKb` | {'int': 5918} |
| `memTotalKb` | {'int': 5918} |
| `otherPssKb` | {'int': 5918} |
| `processes` | {'int': 5918} |
| `pssFallbackProcesses` | {'int': 5918} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
