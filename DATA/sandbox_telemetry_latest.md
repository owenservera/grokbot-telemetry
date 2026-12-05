# sandbox_telemetry_parse — 2026-12-06 00:43:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1547631 lines=3432
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3420 |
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
| `chromeBrowserPssKb` | {'int': 3420} |
| `chromeGpuPssKb` | {'int': 3420} |
| `chromeOtherPssKb` | {'int': 3420} |
| `chromeProcesses` | {'int': 3420} |
| `chromeProfiles` | {'int': 3420} |
| `chromeRendererMaxPssKb` | {'int': 3420} |
| `chromeRendererPssKb` | {'int': 3420} |
| `chromeRenderers` | {'int': 3420} |
| `chromeTabs` | {'int': 3420} |
| `chromeTabsProbedProfiles` | {'int': 3420} |
| `chromeUtilityPssKb` | {'int': 3420} |
| `desktopPssKb` | {'int': 3420} |
| `hostPssKb` | {'int': 3420} |
| `kind` | {'str': 3420} |
| `memAvailableKb` | {'int': 3420} |
| `memTotalKb` | {'int': 3420} |
| `otherPssKb` | {'int': 3420} |
| `processes` | {'int': 3420} |
| `pssFallbackProcesses` | {'int': 3420} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
