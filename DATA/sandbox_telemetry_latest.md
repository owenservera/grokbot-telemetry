# sandbox_telemetry_parse — 2026-12-03 21:48:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=599197 lines=1333
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1323 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 1323} |
| `chromeGpuPssKb` | {'int': 1323} |
| `chromeOtherPssKb` | {'int': 1323} |
| `chromeProcesses` | {'int': 1323} |
| `chromeProfiles` | {'int': 1323} |
| `chromeRendererMaxPssKb` | {'int': 1323} |
| `chromeRendererPssKb` | {'int': 1323} |
| `chromeRenderers` | {'int': 1323} |
| `chromeTabs` | {'int': 1323} |
| `chromeTabsProbedProfiles` | {'int': 1323} |
| `chromeUtilityPssKb` | {'int': 1323} |
| `desktopPssKb` | {'int': 1323} |
| `hostPssKb` | {'int': 1323} |
| `kind` | {'str': 1323} |
| `memAvailableKb` | {'int': 1323} |
| `memTotalKb` | {'int': 1323} |
| `otherPssKb` | {'int': 1323} |
| `processes` | {'int': 1323} |
| `pssFallbackProcesses` | {'int': 1323} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
