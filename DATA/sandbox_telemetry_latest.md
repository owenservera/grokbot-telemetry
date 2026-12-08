# sandbox_telemetry_parse — 2026-12-08 09:54:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2698228 lines=5974
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5962 |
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
| `chromeBrowserPssKb` | {'int': 5962} |
| `chromeGpuPssKb` | {'int': 5962} |
| `chromeOtherPssKb` | {'int': 5962} |
| `chromeProcesses` | {'int': 5962} |
| `chromeProfiles` | {'int': 5962} |
| `chromeRendererMaxPssKb` | {'int': 5962} |
| `chromeRendererPssKb` | {'int': 5962} |
| `chromeRenderers` | {'int': 5962} |
| `chromeTabs` | {'int': 5962} |
| `chromeTabsProbedProfiles` | {'int': 5962} |
| `chromeUtilityPssKb` | {'int': 5962} |
| `desktopPssKb` | {'int': 5962} |
| `hostPssKb` | {'int': 5962} |
| `kind` | {'str': 5962} |
| `memAvailableKb` | {'int': 5962} |
| `memTotalKb` | {'int': 5962} |
| `otherPssKb` | {'int': 5962} |
| `processes` | {'int': 5962} |
| `pssFallbackProcesses` | {'int': 5962} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
