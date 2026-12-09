# sandbox_telemetry_parse — 2026-12-09 19:07:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3352251 lines=7423
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7407 |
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
| `chromeBrowserPssKb` | {'int': 7407} |
| `chromeGpuPssKb` | {'int': 7407} |
| `chromeOtherPssKb` | {'int': 7407} |
| `chromeProcesses` | {'int': 7407} |
| `chromeProfiles` | {'int': 7407} |
| `chromeRendererMaxPssKb` | {'int': 7407} |
| `chromeRendererPssKb` | {'int': 7407} |
| `chromeRenderers` | {'int': 7407} |
| `chromeTabs` | {'int': 7407} |
| `chromeTabsProbedProfiles` | {'int': 7407} |
| `chromeUtilityPssKb` | {'int': 7407} |
| `desktopPssKb` | {'int': 7407} |
| `hostPssKb` | {'int': 7407} |
| `kind` | {'str': 7407} |
| `memAvailableKb` | {'int': 7407} |
| `memTotalKb` | {'int': 7407} |
| `otherPssKb` | {'int': 7407} |
| `processes` | {'int': 7407} |
| `pssFallbackProcesses` | {'int': 7407} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
