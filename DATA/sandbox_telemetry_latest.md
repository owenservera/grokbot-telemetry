# sandbox_telemetry_parse — 2026-12-08 16:08:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2826252 lines=6257
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6245 |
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
| `chromeBrowserPssKb` | {'int': 6245} |
| `chromeGpuPssKb` | {'int': 6245} |
| `chromeOtherPssKb` | {'int': 6245} |
| `chromeProcesses` | {'int': 6245} |
| `chromeProfiles` | {'int': 6245} |
| `chromeRendererMaxPssKb` | {'int': 6245} |
| `chromeRendererPssKb` | {'int': 6245} |
| `chromeRenderers` | {'int': 6245} |
| `chromeTabs` | {'int': 6245} |
| `chromeTabsProbedProfiles` | {'int': 6245} |
| `chromeUtilityPssKb` | {'int': 6245} |
| `desktopPssKb` | {'int': 6245} |
| `hostPssKb` | {'int': 6245} |
| `kind` | {'str': 6245} |
| `memAvailableKb` | {'int': 6245} |
| `memTotalKb` | {'int': 6245} |
| `otherPssKb` | {'int': 6245} |
| `processes` | {'int': 6245} |
| `pssFallbackProcesses` | {'int': 6245} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
