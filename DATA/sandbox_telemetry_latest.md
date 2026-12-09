# sandbox_telemetry_parse — 2026-12-09 15:48:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3287326 lines=7278
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7264 |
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
| `chromeBrowserPssKb` | {'int': 7264} |
| `chromeGpuPssKb` | {'int': 7264} |
| `chromeOtherPssKb` | {'int': 7264} |
| `chromeProcesses` | {'int': 7264} |
| `chromeProfiles` | {'int': 7264} |
| `chromeRendererMaxPssKb` | {'int': 7264} |
| `chromeRendererPssKb` | {'int': 7264} |
| `chromeRenderers` | {'int': 7264} |
| `chromeTabs` | {'int': 7264} |
| `chromeTabsProbedProfiles` | {'int': 7264} |
| `chromeUtilityPssKb` | {'int': 7264} |
| `desktopPssKb` | {'int': 7264} |
| `hostPssKb` | {'int': 7264} |
| `kind` | {'str': 7264} |
| `memAvailableKb` | {'int': 7264} |
| `memTotalKb` | {'int': 7264} |
| `otherPssKb` | {'int': 7264} |
| `processes` | {'int': 7264} |
| `pssFallbackProcesses` | {'int': 7264} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
