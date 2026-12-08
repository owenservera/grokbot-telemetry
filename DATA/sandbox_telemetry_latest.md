# sandbox_telemetry_parse — 2026-12-08 02:28:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2540750 lines=5626
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5614 |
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
| `chromeBrowserPssKb` | {'int': 5614} |
| `chromeGpuPssKb` | {'int': 5614} |
| `chromeOtherPssKb` | {'int': 5614} |
| `chromeProcesses` | {'int': 5614} |
| `chromeProfiles` | {'int': 5614} |
| `chromeRendererMaxPssKb` | {'int': 5614} |
| `chromeRendererPssKb` | {'int': 5614} |
| `chromeRenderers` | {'int': 5614} |
| `chromeTabs` | {'int': 5614} |
| `chromeTabsProbedProfiles` | {'int': 5614} |
| `chromeUtilityPssKb` | {'int': 5614} |
| `desktopPssKb` | {'int': 5614} |
| `hostPssKb` | {'int': 5614} |
| `kind` | {'str': 5614} |
| `memAvailableKb` | {'int': 5614} |
| `memTotalKb` | {'int': 5614} |
| `otherPssKb` | {'int': 5614} |
| `processes` | {'int': 5614} |
| `pssFallbackProcesses` | {'int': 5614} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
