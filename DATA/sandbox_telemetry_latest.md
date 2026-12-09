# sandbox_telemetry_parse — 2026-12-09 05:17:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3080185 lines=6820
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6806 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6806} |
| `chromeGpuPssKb` | {'int': 6806} |
| `chromeOtherPssKb` | {'int': 6806} |
| `chromeProcesses` | {'int': 6806} |
| `chromeProfiles` | {'int': 6806} |
| `chromeRendererMaxPssKb` | {'int': 6806} |
| `chromeRendererPssKb` | {'int': 6806} |
| `chromeRenderers` | {'int': 6806} |
| `chromeTabs` | {'int': 6806} |
| `chromeTabsProbedProfiles` | {'int': 6806} |
| `chromeUtilityPssKb` | {'int': 6806} |
| `desktopPssKb` | {'int': 6806} |
| `hostPssKb` | {'int': 6806} |
| `kind` | {'str': 6806} |
| `memAvailableKb` | {'int': 6806} |
| `memTotalKb` | {'int': 6806} |
| `otherPssKb` | {'int': 6806} |
| `processes` | {'int': 6806} |
| `pssFallbackProcesses` | {'int': 6806} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
