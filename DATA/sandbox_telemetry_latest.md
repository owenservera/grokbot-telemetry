# sandbox_telemetry_parse — 2026-12-08 11:30:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2732154 lines=6049
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6037 |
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
| `chromeBrowserPssKb` | {'int': 6037} |
| `chromeGpuPssKb` | {'int': 6037} |
| `chromeOtherPssKb` | {'int': 6037} |
| `chromeProcesses` | {'int': 6037} |
| `chromeProfiles` | {'int': 6037} |
| `chromeRendererMaxPssKb` | {'int': 6037} |
| `chromeRendererPssKb` | {'int': 6037} |
| `chromeRenderers` | {'int': 6037} |
| `chromeTabs` | {'int': 6037} |
| `chromeTabsProbedProfiles` | {'int': 6037} |
| `chromeUtilityPssKb` | {'int': 6037} |
| `desktopPssKb` | {'int': 6037} |
| `hostPssKb` | {'int': 6037} |
| `kind` | {'str': 6037} |
| `memAvailableKb` | {'int': 6037} |
| `memTotalKb` | {'int': 6037} |
| `otherPssKb` | {'int': 6037} |
| `processes` | {'int': 6037} |
| `pssFallbackProcesses` | {'int': 6037} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
