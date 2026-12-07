# sandbox_telemetry_parse — 2026-12-07 16:09:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2327917 lines=5156
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5144 |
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
| `chromeBrowserPssKb` | {'int': 5144} |
| `chromeGpuPssKb` | {'int': 5144} |
| `chromeOtherPssKb` | {'int': 5144} |
| `chromeProcesses` | {'int': 5144} |
| `chromeProfiles` | {'int': 5144} |
| `chromeRendererMaxPssKb` | {'int': 5144} |
| `chromeRendererPssKb` | {'int': 5144} |
| `chromeRenderers` | {'int': 5144} |
| `chromeTabs` | {'int': 5144} |
| `chromeTabsProbedProfiles` | {'int': 5144} |
| `chromeUtilityPssKb` | {'int': 5144} |
| `desktopPssKb` | {'int': 5144} |
| `hostPssKb` | {'int': 5144} |
| `kind` | {'str': 5144} |
| `memAvailableKb` | {'int': 5144} |
| `memTotalKb` | {'int': 5144} |
| `otherPssKb` | {'int': 5144} |
| `processes` | {'int': 5144} |
| `pssFallbackProcesses` | {'int': 5144} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
