# sandbox_telemetry_parse — 2026-12-05 21:59:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1492914 lines=3311
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3299 |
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
| `chromeBrowserPssKb` | {'int': 3299} |
| `chromeGpuPssKb` | {'int': 3299} |
| `chromeOtherPssKb` | {'int': 3299} |
| `chromeProcesses` | {'int': 3299} |
| `chromeProfiles` | {'int': 3299} |
| `chromeRendererMaxPssKb` | {'int': 3299} |
| `chromeRendererPssKb` | {'int': 3299} |
| `chromeRenderers` | {'int': 3299} |
| `chromeTabs` | {'int': 3299} |
| `chromeTabsProbedProfiles` | {'int': 3299} |
| `chromeUtilityPssKb` | {'int': 3299} |
| `desktopPssKb` | {'int': 3299} |
| `hostPssKb` | {'int': 3299} |
| `kind` | {'str': 3299} |
| `memAvailableKb` | {'int': 3299} |
| `memTotalKb` | {'int': 3299} |
| `otherPssKb` | {'int': 3299} |
| `processes` | {'int': 3299} |
| `pssFallbackProcesses` | {'int': 3299} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
