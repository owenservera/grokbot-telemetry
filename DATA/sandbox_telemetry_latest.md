# sandbox_telemetry_parse — 2026-11-29 23:58:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1617376 lines=3581
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3573 |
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
| `chromeBrowserPssKb` | {'int': 3573} |
| `chromeGpuPssKb` | {'int': 3573} |
| `chromeOtherPssKb` | {'int': 3573} |
| `chromeProcesses` | {'int': 3573} |
| `chromeProfiles` | {'int': 3573} |
| `chromeRendererMaxPssKb` | {'int': 3573} |
| `chromeRendererPssKb` | {'int': 3573} |
| `chromeRenderers` | {'int': 3573} |
| `chromeTabs` | {'int': 3573} |
| `chromeTabsProbedProfiles` | {'int': 3573} |
| `chromeUtilityPssKb` | {'int': 3573} |
| `desktopPssKb` | {'int': 3573} |
| `hostPssKb` | {'int': 3573} |
| `kind` | {'str': 3573} |
| `memAvailableKb` | {'int': 3573} |
| `memTotalKb` | {'int': 3573} |
| `otherPssKb` | {'int': 3573} |
| `processes` | {'int': 3573} |
| `pssFallbackProcesses` | {'int': 3573} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
