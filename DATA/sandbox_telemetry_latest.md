# sandbox_telemetry_parse — 2026-12-09 08:20:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3137606 lines=6947
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6933 |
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
| `chromeBrowserPssKb` | {'int': 6933} |
| `chromeGpuPssKb` | {'int': 6933} |
| `chromeOtherPssKb` | {'int': 6933} |
| `chromeProcesses` | {'int': 6933} |
| `chromeProfiles` | {'int': 6933} |
| `chromeRendererMaxPssKb` | {'int': 6933} |
| `chromeRendererPssKb` | {'int': 6933} |
| `chromeRenderers` | {'int': 6933} |
| `chromeTabs` | {'int': 6933} |
| `chromeTabsProbedProfiles` | {'int': 6933} |
| `chromeUtilityPssKb` | {'int': 6933} |
| `desktopPssKb` | {'int': 6933} |
| `hostPssKb` | {'int': 6933} |
| `kind` | {'str': 6933} |
| `memAvailableKb` | {'int': 6933} |
| `memTotalKb` | {'int': 6933} |
| `otherPssKb` | {'int': 6933} |
| `processes` | {'int': 6933} |
| `pssFallbackProcesses` | {'int': 6933} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
