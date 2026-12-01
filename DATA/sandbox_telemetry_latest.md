# sandbox_telemetry_parse — 2026-12-01 21:36:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2478722 lines=5487
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5477 |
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
| `chromeBrowserPssKb` | {'int': 5477} |
| `chromeGpuPssKb` | {'int': 5477} |
| `chromeOtherPssKb` | {'int': 5477} |
| `chromeProcesses` | {'int': 5477} |
| `chromeProfiles` | {'int': 5477} |
| `chromeRendererMaxPssKb` | {'int': 5477} |
| `chromeRendererPssKb` | {'int': 5477} |
| `chromeRenderers` | {'int': 5477} |
| `chromeTabs` | {'int': 5477} |
| `chromeTabsProbedProfiles` | {'int': 5477} |
| `chromeUtilityPssKb` | {'int': 5477} |
| `desktopPssKb` | {'int': 5477} |
| `hostPssKb` | {'int': 5477} |
| `kind` | {'str': 5477} |
| `memAvailableKb` | {'int': 5477} |
| `memTotalKb` | {'int': 5477} |
| `otherPssKb` | {'int': 5477} |
| `processes` | {'int': 5477} |
| `pssFallbackProcesses` | {'int': 5477} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
