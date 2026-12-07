# sandbox_telemetry_parse — 2026-12-07 12:50:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2262698 lines=5012
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5000 |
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
| `chromeBrowserPssKb` | {'int': 5000} |
| `chromeGpuPssKb` | {'int': 5000} |
| `chromeOtherPssKb` | {'int': 5000} |
| `chromeProcesses` | {'int': 5000} |
| `chromeProfiles` | {'int': 5000} |
| `chromeRendererMaxPssKb` | {'int': 5000} |
| `chromeRendererPssKb` | {'int': 5000} |
| `chromeRenderers` | {'int': 5000} |
| `chromeTabs` | {'int': 5000} |
| `chromeTabsProbedProfiles` | {'int': 5000} |
| `chromeUtilityPssKb` | {'int': 5000} |
| `desktopPssKb` | {'int': 5000} |
| `hostPssKb` | {'int': 5000} |
| `kind` | {'str': 5000} |
| `memAvailableKb` | {'int': 5000} |
| `memTotalKb` | {'int': 5000} |
| `otherPssKb` | {'int': 5000} |
| `processes` | {'int': 5000} |
| `pssFallbackProcesses` | {'int': 5000} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
