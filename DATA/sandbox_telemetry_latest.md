# sandbox_telemetry_parse — 2026-12-06 04:47:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1625430 lines=3604
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3592 |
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
| `chromeBrowserPssKb` | {'int': 3592} |
| `chromeGpuPssKb` | {'int': 3592} |
| `chromeOtherPssKb` | {'int': 3592} |
| `chromeProcesses` | {'int': 3592} |
| `chromeProfiles` | {'int': 3592} |
| `chromeRendererMaxPssKb` | {'int': 3592} |
| `chromeRendererPssKb` | {'int': 3592} |
| `chromeRenderers` | {'int': 3592} |
| `chromeTabs` | {'int': 3592} |
| `chromeTabsProbedProfiles` | {'int': 3592} |
| `chromeUtilityPssKb` | {'int': 3592} |
| `desktopPssKb` | {'int': 3592} |
| `hostPssKb` | {'int': 3592} |
| `kind` | {'str': 3592} |
| `memAvailableKb` | {'int': 3592} |
| `memTotalKb` | {'int': 3592} |
| `otherPssKb` | {'int': 3592} |
| `processes` | {'int': 3592} |
| `pssFallbackProcesses` | {'int': 3592} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
