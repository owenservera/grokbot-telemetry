# sandbox_telemetry_parse — 2026-12-09 21:03:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3389397 lines=7505
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7489 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7489} |
| `chromeGpuPssKb` | {'int': 7489} |
| `chromeOtherPssKb` | {'int': 7489} |
| `chromeProcesses` | {'int': 7489} |
| `chromeProfiles` | {'int': 7489} |
| `chromeRendererMaxPssKb` | {'int': 7489} |
| `chromeRendererPssKb` | {'int': 7489} |
| `chromeRenderers` | {'int': 7489} |
| `chromeTabs` | {'int': 7489} |
| `chromeTabsProbedProfiles` | {'int': 7489} |
| `chromeUtilityPssKb` | {'int': 7489} |
| `desktopPssKb` | {'int': 7489} |
| `hostPssKb` | {'int': 7489} |
| `kind` | {'str': 7489} |
| `memAvailableKb` | {'int': 7489} |
| `memTotalKb` | {'int': 7489} |
| `otherPssKb` | {'int': 7489} |
| `processes` | {'int': 7489} |
| `pssFallbackProcesses` | {'int': 7489} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
