# sandbox_telemetry_parse — 2026-12-08 04:37:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2587827 lines=5730
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5718 |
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
| `chromeBrowserPssKb` | {'int': 5718} |
| `chromeGpuPssKb` | {'int': 5718} |
| `chromeOtherPssKb` | {'int': 5718} |
| `chromeProcesses` | {'int': 5718} |
| `chromeProfiles` | {'int': 5718} |
| `chromeRendererMaxPssKb` | {'int': 5718} |
| `chromeRendererPssKb` | {'int': 5718} |
| `chromeRenderers` | {'int': 5718} |
| `chromeTabs` | {'int': 5718} |
| `chromeTabsProbedProfiles` | {'int': 5718} |
| `chromeUtilityPssKb` | {'int': 5718} |
| `desktopPssKb` | {'int': 5718} |
| `hostPssKb` | {'int': 5718} |
| `kind` | {'str': 5718} |
| `memAvailableKb` | {'int': 5718} |
| `memTotalKb` | {'int': 5718} |
| `otherPssKb` | {'int': 5718} |
| `processes` | {'int': 5718} |
| `pssFallbackProcesses` | {'int': 5718} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
