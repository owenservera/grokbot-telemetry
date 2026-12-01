# sandbox_telemetry_parse — 2026-12-01 14:14:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2347852 lines=5196
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5188 |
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
| `chromeBrowserPssKb` | {'int': 5188} |
| `chromeGpuPssKb` | {'int': 5188} |
| `chromeOtherPssKb` | {'int': 5188} |
| `chromeProcesses` | {'int': 5188} |
| `chromeProfiles` | {'int': 5188} |
| `chromeRendererMaxPssKb` | {'int': 5188} |
| `chromeRendererPssKb` | {'int': 5188} |
| `chromeRenderers` | {'int': 5188} |
| `chromeTabs` | {'int': 5188} |
| `chromeTabsProbedProfiles` | {'int': 5188} |
| `chromeUtilityPssKb` | {'int': 5188} |
| `desktopPssKb` | {'int': 5188} |
| `hostPssKb` | {'int': 5188} |
| `kind` | {'str': 5188} |
| `memAvailableKb` | {'int': 5188} |
| `memTotalKb` | {'int': 5188} |
| `otherPssKb` | {'int': 5188} |
| `processes` | {'int': 5188} |
| `pssFallbackProcesses` | {'int': 5188} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
