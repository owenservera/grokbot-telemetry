# sandbox_telemetry_parse — 2026-11-29 04:31:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1214610 lines=2691
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2683 |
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
| `chromeBrowserPssKb` | {'int': 2683} |
| `chromeGpuPssKb` | {'int': 2683} |
| `chromeOtherPssKb` | {'int': 2683} |
| `chromeProcesses` | {'int': 2683} |
| `chromeProfiles` | {'int': 2683} |
| `chromeRendererMaxPssKb` | {'int': 2683} |
| `chromeRendererPssKb` | {'int': 2683} |
| `chromeRenderers` | {'int': 2683} |
| `chromeTabs` | {'int': 2683} |
| `chromeTabsProbedProfiles` | {'int': 2683} |
| `chromeUtilityPssKb` | {'int': 2683} |
| `desktopPssKb` | {'int': 2683} |
| `hostPssKb` | {'int': 2683} |
| `kind` | {'str': 2683} |
| `memAvailableKb` | {'int': 2683} |
| `memTotalKb` | {'int': 2683} |
| `otherPssKb` | {'int': 2683} |
| `processes` | {'int': 2683} |
| `pssFallbackProcesses` | {'int': 2683} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
