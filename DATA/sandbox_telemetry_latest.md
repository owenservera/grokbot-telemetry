# sandbox_telemetry_parse — 2026-12-04 19:43:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1024440 lines=2275
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2263 |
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
| `chromeBrowserPssKb` | {'int': 2263} |
| `chromeGpuPssKb` | {'int': 2263} |
| `chromeOtherPssKb` | {'int': 2263} |
| `chromeProcesses` | {'int': 2263} |
| `chromeProfiles` | {'int': 2263} |
| `chromeRendererMaxPssKb` | {'int': 2263} |
| `chromeRendererPssKb` | {'int': 2263} |
| `chromeRenderers` | {'int': 2263} |
| `chromeTabs` | {'int': 2263} |
| `chromeTabsProbedProfiles` | {'int': 2263} |
| `chromeUtilityPssKb` | {'int': 2263} |
| `desktopPssKb` | {'int': 2263} |
| `hostPssKb` | {'int': 2263} |
| `kind` | {'str': 2263} |
| `memAvailableKb` | {'int': 2263} |
| `memTotalKb` | {'int': 2263} |
| `otherPssKb` | {'int': 2263} |
| `processes` | {'int': 2263} |
| `pssFallbackProcesses` | {'int': 2263} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
