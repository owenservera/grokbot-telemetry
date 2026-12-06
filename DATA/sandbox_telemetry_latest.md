# sandbox_telemetry_parse — 2026-12-06 01:20:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1559396 lines=3458
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3446 |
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
| `chromeBrowserPssKb` | {'int': 3446} |
| `chromeGpuPssKb` | {'int': 3446} |
| `chromeOtherPssKb` | {'int': 3446} |
| `chromeProcesses` | {'int': 3446} |
| `chromeProfiles` | {'int': 3446} |
| `chromeRendererMaxPssKb` | {'int': 3446} |
| `chromeRendererPssKb` | {'int': 3446} |
| `chromeRenderers` | {'int': 3446} |
| `chromeTabs` | {'int': 3446} |
| `chromeTabsProbedProfiles` | {'int': 3446} |
| `chromeUtilityPssKb` | {'int': 3446} |
| `desktopPssKb` | {'int': 3446} |
| `hostPssKb` | {'int': 3446} |
| `kind` | {'str': 3446} |
| `memAvailableKb` | {'int': 3446} |
| `memTotalKb` | {'int': 3446} |
| `otherPssKb` | {'int': 3446} |
| `processes` | {'int': 3446} |
| `pssFallbackProcesses` | {'int': 3446} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
