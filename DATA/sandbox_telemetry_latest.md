# sandbox_telemetry_parse — 2026-12-09 11:02:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3191869 lines=7067
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7053 |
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
| `chromeBrowserPssKb` | {'int': 7053} |
| `chromeGpuPssKb` | {'int': 7053} |
| `chromeOtherPssKb` | {'int': 7053} |
| `chromeProcesses` | {'int': 7053} |
| `chromeProfiles` | {'int': 7053} |
| `chromeRendererMaxPssKb` | {'int': 7053} |
| `chromeRendererPssKb` | {'int': 7053} |
| `chromeRenderers` | {'int': 7053} |
| `chromeTabs` | {'int': 7053} |
| `chromeTabsProbedProfiles` | {'int': 7053} |
| `chromeUtilityPssKb` | {'int': 7053} |
| `desktopPssKb` | {'int': 7053} |
| `hostPssKb` | {'int': 7053} |
| `kind` | {'str': 7053} |
| `memAvailableKb` | {'int': 7053} |
| `memTotalKb` | {'int': 7053} |
| `otherPssKb` | {'int': 7053} |
| `processes` | {'int': 7053} |
| `pssFallbackProcesses` | {'int': 7053} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
