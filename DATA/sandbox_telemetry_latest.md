# sandbox_telemetry_parse — 2026-11-29 17:05:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1482935 lines=3284
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3276 |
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
| `chromeBrowserPssKb` | {'int': 3276} |
| `chromeGpuPssKb` | {'int': 3276} |
| `chromeOtherPssKb` | {'int': 3276} |
| `chromeProcesses` | {'int': 3276} |
| `chromeProfiles` | {'int': 3276} |
| `chromeRendererMaxPssKb` | {'int': 3276} |
| `chromeRendererPssKb` | {'int': 3276} |
| `chromeRenderers` | {'int': 3276} |
| `chromeTabs` | {'int': 3276} |
| `chromeTabsProbedProfiles` | {'int': 3276} |
| `chromeUtilityPssKb` | {'int': 3276} |
| `desktopPssKb` | {'int': 3276} |
| `hostPssKb` | {'int': 3276} |
| `kind` | {'str': 3276} |
| `memAvailableKb` | {'int': 3276} |
| `memTotalKb` | {'int': 3276} |
| `otherPssKb` | {'int': 3276} |
| `processes` | {'int': 3276} |
| `pssFallbackProcesses` | {'int': 3276} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
