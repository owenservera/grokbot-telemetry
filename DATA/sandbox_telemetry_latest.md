# sandbox_telemetry_parse — 2026-12-07 13:41:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2283989 lines=5059
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5047 |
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
| `chromeBrowserPssKb` | {'int': 5047} |
| `chromeGpuPssKb` | {'int': 5047} |
| `chromeOtherPssKb` | {'int': 5047} |
| `chromeProcesses` | {'int': 5047} |
| `chromeProfiles` | {'int': 5047} |
| `chromeRendererMaxPssKb` | {'int': 5047} |
| `chromeRendererPssKb` | {'int': 5047} |
| `chromeRenderers` | {'int': 5047} |
| `chromeTabs` | {'int': 5047} |
| `chromeTabsProbedProfiles` | {'int': 5047} |
| `chromeUtilityPssKb` | {'int': 5047} |
| `desktopPssKb` | {'int': 5047} |
| `hostPssKb` | {'int': 5047} |
| `kind` | {'str': 5047} |
| `memAvailableKb` | {'int': 5047} |
| `memTotalKb` | {'int': 5047} |
| `otherPssKb` | {'int': 5047} |
| `processes` | {'int': 5047} |
| `pssFallbackProcesses` | {'int': 5047} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
