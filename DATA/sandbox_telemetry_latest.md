# sandbox_telemetry_parse — 2026-11-29 04:10:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1206474 lines=2673
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2665 |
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
| `chromeBrowserPssKb` | {'int': 2665} |
| `chromeGpuPssKb` | {'int': 2665} |
| `chromeOtherPssKb` | {'int': 2665} |
| `chromeProcesses` | {'int': 2665} |
| `chromeProfiles` | {'int': 2665} |
| `chromeRendererMaxPssKb` | {'int': 2665} |
| `chromeRendererPssKb` | {'int': 2665} |
| `chromeRenderers` | {'int': 2665} |
| `chromeTabs` | {'int': 2665} |
| `chromeTabsProbedProfiles` | {'int': 2665} |
| `chromeUtilityPssKb` | {'int': 2665} |
| `desktopPssKb` | {'int': 2665} |
| `hostPssKb` | {'int': 2665} |
| `kind` | {'str': 2665} |
| `memAvailableKb` | {'int': 2665} |
| `memTotalKb` | {'int': 2665} |
| `otherPssKb` | {'int': 2665} |
| `processes` | {'int': 2665} |
| `pssFallbackProcesses` | {'int': 2665} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
