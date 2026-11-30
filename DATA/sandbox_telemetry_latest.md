# sandbox_telemetry_parse — 2026-11-30 02:36:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1666679 lines=3690
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3682 |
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
| `chromeBrowserPssKb` | {'int': 3682} |
| `chromeGpuPssKb` | {'int': 3682} |
| `chromeOtherPssKb` | {'int': 3682} |
| `chromeProcesses` | {'int': 3682} |
| `chromeProfiles` | {'int': 3682} |
| `chromeRendererMaxPssKb` | {'int': 3682} |
| `chromeRendererPssKb` | {'int': 3682} |
| `chromeRenderers` | {'int': 3682} |
| `chromeTabs` | {'int': 3682} |
| `chromeTabsProbedProfiles` | {'int': 3682} |
| `chromeUtilityPssKb` | {'int': 3682} |
| `desktopPssKb` | {'int': 3682} |
| `hostPssKb` | {'int': 3682} |
| `kind` | {'str': 3682} |
| `memAvailableKb` | {'int': 3682} |
| `memTotalKb` | {'int': 3682} |
| `otherPssKb` | {'int': 3682} |
| `processes` | {'int': 3682} |
| `pssFallbackProcesses` | {'int': 3682} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
