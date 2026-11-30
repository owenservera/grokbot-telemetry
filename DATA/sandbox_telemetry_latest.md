# sandbox_telemetry_parse — 2026-11-30 10:08:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1810518 lines=4008
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4000 |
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
| `chromeBrowserPssKb` | {'int': 4000} |
| `chromeGpuPssKb` | {'int': 4000} |
| `chromeOtherPssKb` | {'int': 4000} |
| `chromeProcesses` | {'int': 4000} |
| `chromeProfiles` | {'int': 4000} |
| `chromeRendererMaxPssKb` | {'int': 4000} |
| `chromeRendererPssKb` | {'int': 4000} |
| `chromeRenderers` | {'int': 4000} |
| `chromeTabs` | {'int': 4000} |
| `chromeTabsProbedProfiles` | {'int': 4000} |
| `chromeUtilityPssKb` | {'int': 4000} |
| `desktopPssKb` | {'int': 4000} |
| `hostPssKb` | {'int': 4000} |
| `kind` | {'str': 4000} |
| `memAvailableKb` | {'int': 4000} |
| `memTotalKb` | {'int': 4000} |
| `otherPssKb` | {'int': 4000} |
| `processes` | {'int': 4000} |
| `pssFallbackProcesses` | {'int': 4000} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
