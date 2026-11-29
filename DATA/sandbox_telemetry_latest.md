# sandbox_telemetry_parse — 2026-11-29 12:58:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1399192 lines=3099
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3091 |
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
| `chromeBrowserPssKb` | {'int': 3091} |
| `chromeGpuPssKb` | {'int': 3091} |
| `chromeOtherPssKb` | {'int': 3091} |
| `chromeProcesses` | {'int': 3091} |
| `chromeProfiles` | {'int': 3091} |
| `chromeRendererMaxPssKb` | {'int': 3091} |
| `chromeRendererPssKb` | {'int': 3091} |
| `chromeRenderers` | {'int': 3091} |
| `chromeTabs` | {'int': 3091} |
| `chromeTabsProbedProfiles` | {'int': 3091} |
| `chromeUtilityPssKb` | {'int': 3091} |
| `desktopPssKb` | {'int': 3091} |
| `hostPssKb` | {'int': 3091} |
| `kind` | {'str': 3091} |
| `memAvailableKb` | {'int': 3091} |
| `memTotalKb` | {'int': 3091} |
| `otherPssKb` | {'int': 3091} |
| `processes` | {'int': 3091} |
| `pssFallbackProcesses` | {'int': 3091} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
