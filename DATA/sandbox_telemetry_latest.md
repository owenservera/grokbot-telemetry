# sandbox_telemetry_parse — 2026-12-04 16:42:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=966112 lines=2146
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2134 |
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
| `chromeBrowserPssKb` | {'int': 2134} |
| `chromeGpuPssKb` | {'int': 2134} |
| `chromeOtherPssKb` | {'int': 2134} |
| `chromeProcesses` | {'int': 2134} |
| `chromeProfiles` | {'int': 2134} |
| `chromeRendererMaxPssKb` | {'int': 2134} |
| `chromeRendererPssKb` | {'int': 2134} |
| `chromeRenderers` | {'int': 2134} |
| `chromeTabs` | {'int': 2134} |
| `chromeTabsProbedProfiles` | {'int': 2134} |
| `chromeUtilityPssKb` | {'int': 2134} |
| `desktopPssKb` | {'int': 2134} |
| `hostPssKb` | {'int': 2134} |
| `kind` | {'str': 2134} |
| `memAvailableKb` | {'int': 2134} |
| `memTotalKb` | {'int': 2134} |
| `otherPssKb` | {'int': 2134} |
| `processes` | {'int': 2134} |
| `pssFallbackProcesses` | {'int': 2134} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
