# sandbox_telemetry_parse — 2026-12-04 04:10:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=724485 lines=1610
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1600 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 1600} |
| `chromeGpuPssKb` | {'int': 1600} |
| `chromeOtherPssKb` | {'int': 1600} |
| `chromeProcesses` | {'int': 1600} |
| `chromeProfiles` | {'int': 1600} |
| `chromeRendererMaxPssKb` | {'int': 1600} |
| `chromeRendererPssKb` | {'int': 1600} |
| `chromeRenderers` | {'int': 1600} |
| `chromeTabs` | {'int': 1600} |
| `chromeTabsProbedProfiles` | {'int': 1600} |
| `chromeUtilityPssKb` | {'int': 1600} |
| `desktopPssKb` | {'int': 1600} |
| `hostPssKb` | {'int': 1600} |
| `kind` | {'str': 1600} |
| `memAvailableKb` | {'int': 1600} |
| `memTotalKb` | {'int': 1600} |
| `otherPssKb` | {'int': 1600} |
| `processes` | {'int': 1600} |
| `pssFallbackProcesses` | {'int': 1600} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
