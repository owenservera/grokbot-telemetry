# sandbox_telemetry_parse — 2026-12-07 13:27:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2279006 lines=5048
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5036 |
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
| `chromeBrowserPssKb` | {'int': 5036} |
| `chromeGpuPssKb` | {'int': 5036} |
| `chromeOtherPssKb` | {'int': 5036} |
| `chromeProcesses` | {'int': 5036} |
| `chromeProfiles` | {'int': 5036} |
| `chromeRendererMaxPssKb` | {'int': 5036} |
| `chromeRendererPssKb` | {'int': 5036} |
| `chromeRenderers` | {'int': 5036} |
| `chromeTabs` | {'int': 5036} |
| `chromeTabsProbedProfiles` | {'int': 5036} |
| `chromeUtilityPssKb` | {'int': 5036} |
| `desktopPssKb` | {'int': 5036} |
| `hostPssKb` | {'int': 5036} |
| `kind` | {'str': 5036} |
| `memAvailableKb` | {'int': 5036} |
| `memTotalKb` | {'int': 5036} |
| `otherPssKb` | {'int': 5036} |
| `processes` | {'int': 5036} |
| `pssFallbackProcesses` | {'int': 5036} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
