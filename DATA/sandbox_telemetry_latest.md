# sandbox_telemetry_parse — 2026-12-08 01:42:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2522184 lines=5585
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5573 |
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
| `chromeBrowserPssKb` | {'int': 5573} |
| `chromeGpuPssKb` | {'int': 5573} |
| `chromeOtherPssKb` | {'int': 5573} |
| `chromeProcesses` | {'int': 5573} |
| `chromeProfiles` | {'int': 5573} |
| `chromeRendererMaxPssKb` | {'int': 5573} |
| `chromeRendererPssKb` | {'int': 5573} |
| `chromeRenderers` | {'int': 5573} |
| `chromeTabs` | {'int': 5573} |
| `chromeTabsProbedProfiles` | {'int': 5573} |
| `chromeUtilityPssKb` | {'int': 5573} |
| `desktopPssKb` | {'int': 5573} |
| `hostPssKb` | {'int': 5573} |
| `kind` | {'str': 5573} |
| `memAvailableKb` | {'int': 5573} |
| `memTotalKb` | {'int': 5573} |
| `otherPssKb` | {'int': 5573} |
| `processes` | {'int': 5573} |
| `pssFallbackProcesses` | {'int': 5573} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
