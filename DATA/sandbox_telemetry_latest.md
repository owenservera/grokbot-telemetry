# sandbox_telemetry_parse — 2026-11-29 17:55:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1498790 lines=3319
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3311 |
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
| `chromeBrowserPssKb` | {'int': 3311} |
| `chromeGpuPssKb` | {'int': 3311} |
| `chromeOtherPssKb` | {'int': 3311} |
| `chromeProcesses` | {'int': 3311} |
| `chromeProfiles` | {'int': 3311} |
| `chromeRendererMaxPssKb` | {'int': 3311} |
| `chromeRendererPssKb` | {'int': 3311} |
| `chromeRenderers` | {'int': 3311} |
| `chromeTabs` | {'int': 3311} |
| `chromeTabsProbedProfiles` | {'int': 3311} |
| `chromeUtilityPssKb` | {'int': 3311} |
| `desktopPssKb` | {'int': 3311} |
| `hostPssKb` | {'int': 3311} |
| `kind` | {'str': 3311} |
| `memAvailableKb` | {'int': 3311} |
| `memTotalKb` | {'int': 3311} |
| `otherPssKb` | {'int': 3311} |
| `processes` | {'int': 3311} |
| `pssFallbackProcesses` | {'int': 3311} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
