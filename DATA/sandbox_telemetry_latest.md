# sandbox_telemetry_parse — 2026-12-08 06:13:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2623146 lines=5808
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5796 |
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
| `chromeBrowserPssKb` | {'int': 5796} |
| `chromeGpuPssKb` | {'int': 5796} |
| `chromeOtherPssKb` | {'int': 5796} |
| `chromeProcesses` | {'int': 5796} |
| `chromeProfiles` | {'int': 5796} |
| `chromeRendererMaxPssKb` | {'int': 5796} |
| `chromeRendererPssKb` | {'int': 5796} |
| `chromeRenderers` | {'int': 5796} |
| `chromeTabs` | {'int': 5796} |
| `chromeTabsProbedProfiles` | {'int': 5796} |
| `chromeUtilityPssKb` | {'int': 5796} |
| `desktopPssKb` | {'int': 5796} |
| `hostPssKb` | {'int': 5796} |
| `kind` | {'str': 5796} |
| `memAvailableKb` | {'int': 5796} |
| `memTotalKb` | {'int': 5796} |
| `otherPssKb` | {'int': 5796} |
| `processes` | {'int': 5796} |
| `pssFallbackProcesses` | {'int': 5796} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
