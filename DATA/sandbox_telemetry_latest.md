# sandbox_telemetry_parse — 2026-11-29 15:37:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1453047 lines=3218
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3210 |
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
| `chromeBrowserPssKb` | {'int': 3210} |
| `chromeGpuPssKb` | {'int': 3210} |
| `chromeOtherPssKb` | {'int': 3210} |
| `chromeProcesses` | {'int': 3210} |
| `chromeProfiles` | {'int': 3210} |
| `chromeRendererMaxPssKb` | {'int': 3210} |
| `chromeRendererPssKb` | {'int': 3210} |
| `chromeRenderers` | {'int': 3210} |
| `chromeTabs` | {'int': 3210} |
| `chromeTabsProbedProfiles` | {'int': 3210} |
| `chromeUtilityPssKb` | {'int': 3210} |
| `desktopPssKb` | {'int': 3210} |
| `hostPssKb` | {'int': 3210} |
| `kind` | {'str': 3210} |
| `memAvailableKb` | {'int': 3210} |
| `memTotalKb` | {'int': 3210} |
| `otherPssKb` | {'int': 3210} |
| `processes` | {'int': 3210} |
| `pssFallbackProcesses` | {'int': 3210} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
