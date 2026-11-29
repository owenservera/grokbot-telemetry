# sandbox_telemetry_parse — 2026-11-29 01:39:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1153513 lines=2556
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2548 |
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
| `chromeBrowserPssKb` | {'int': 2548} |
| `chromeGpuPssKb` | {'int': 2548} |
| `chromeOtherPssKb` | {'int': 2548} |
| `chromeProcesses` | {'int': 2548} |
| `chromeProfiles` | {'int': 2548} |
| `chromeRendererMaxPssKb` | {'int': 2548} |
| `chromeRendererPssKb` | {'int': 2548} |
| `chromeRenderers` | {'int': 2548} |
| `chromeTabs` | {'int': 2548} |
| `chromeTabsProbedProfiles` | {'int': 2548} |
| `chromeUtilityPssKb` | {'int': 2548} |
| `desktopPssKb` | {'int': 2548} |
| `hostPssKb` | {'int': 2548} |
| `kind` | {'str': 2548} |
| `memAvailableKb` | {'int': 2548} |
| `memTotalKb` | {'int': 2548} |
| `otherPssKb` | {'int': 2548} |
| `processes` | {'int': 2548} |
| `pssFallbackProcesses` | {'int': 2548} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
