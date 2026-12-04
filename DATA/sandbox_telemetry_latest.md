# sandbox_telemetry_parse — 2026-12-04 17:05:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=972892 lines=2161
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2149 |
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
| `chromeBrowserPssKb` | {'int': 2149} |
| `chromeGpuPssKb` | {'int': 2149} |
| `chromeOtherPssKb` | {'int': 2149} |
| `chromeProcesses` | {'int': 2149} |
| `chromeProfiles` | {'int': 2149} |
| `chromeRendererMaxPssKb` | {'int': 2149} |
| `chromeRendererPssKb` | {'int': 2149} |
| `chromeRenderers` | {'int': 2149} |
| `chromeTabs` | {'int': 2149} |
| `chromeTabsProbedProfiles` | {'int': 2149} |
| `chromeUtilityPssKb` | {'int': 2149} |
| `desktopPssKb` | {'int': 2149} |
| `hostPssKb` | {'int': 2149} |
| `kind` | {'str': 2149} |
| `memAvailableKb` | {'int': 2149} |
| `memTotalKb` | {'int': 2149} |
| `otherPssKb` | {'int': 2149} |
| `processes` | {'int': 2149} |
| `pssFallbackProcesses` | {'int': 2149} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
