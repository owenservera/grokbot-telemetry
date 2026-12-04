# sandbox_telemetry_parse — 2026-12-04 13:48:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=905508 lines=2012
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2000 |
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
| `chromeBrowserPssKb` | {'int': 2000} |
| `chromeGpuPssKb` | {'int': 2000} |
| `chromeOtherPssKb` | {'int': 2000} |
| `chromeProcesses` | {'int': 2000} |
| `chromeProfiles` | {'int': 2000} |
| `chromeRendererMaxPssKb` | {'int': 2000} |
| `chromeRendererPssKb` | {'int': 2000} |
| `chromeRenderers` | {'int': 2000} |
| `chromeTabs` | {'int': 2000} |
| `chromeTabsProbedProfiles` | {'int': 2000} |
| `chromeUtilityPssKb` | {'int': 2000} |
| `desktopPssKb` | {'int': 2000} |
| `hostPssKb` | {'int': 2000} |
| `kind` | {'str': 2000} |
| `memAvailableKb` | {'int': 2000} |
| `memTotalKb` | {'int': 2000} |
| `otherPssKb` | {'int': 2000} |
| `processes` | {'int': 2000} |
| `pssFallbackProcesses` | {'int': 2000} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
