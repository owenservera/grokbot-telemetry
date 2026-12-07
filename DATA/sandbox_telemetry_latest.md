# sandbox_telemetry_parse — 2026-12-07 17:40:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2361863 lines=5231
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5219 |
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
| `chromeBrowserPssKb` | {'int': 5219} |
| `chromeGpuPssKb` | {'int': 5219} |
| `chromeOtherPssKb` | {'int': 5219} |
| `chromeProcesses` | {'int': 5219} |
| `chromeProfiles` | {'int': 5219} |
| `chromeRendererMaxPssKb` | {'int': 5219} |
| `chromeRendererPssKb` | {'int': 5219} |
| `chromeRenderers` | {'int': 5219} |
| `chromeTabs` | {'int': 5219} |
| `chromeTabsProbedProfiles` | {'int': 5219} |
| `chromeUtilityPssKb` | {'int': 5219} |
| `desktopPssKb` | {'int': 5219} |
| `hostPssKb` | {'int': 5219} |
| `kind` | {'str': 5219} |
| `memAvailableKb` | {'int': 5219} |
| `memTotalKb` | {'int': 5219} |
| `otherPssKb` | {'int': 5219} |
| `processes` | {'int': 5219} |
| `pssFallbackProcesses` | {'int': 5219} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
