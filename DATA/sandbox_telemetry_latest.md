# sandbox_telemetry_parse — 2026-11-30 20:10:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2012345 lines=4454
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4446 |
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
| `chromeBrowserPssKb` | {'int': 4446} |
| `chromeGpuPssKb` | {'int': 4446} |
| `chromeOtherPssKb` | {'int': 4446} |
| `chromeProcesses` | {'int': 4446} |
| `chromeProfiles` | {'int': 4446} |
| `chromeRendererMaxPssKb` | {'int': 4446} |
| `chromeRendererPssKb` | {'int': 4446} |
| `chromeRenderers` | {'int': 4446} |
| `chromeTabs` | {'int': 4446} |
| `chromeTabsProbedProfiles` | {'int': 4446} |
| `chromeUtilityPssKb` | {'int': 4446} |
| `desktopPssKb` | {'int': 4446} |
| `hostPssKb` | {'int': 4446} |
| `kind` | {'str': 4446} |
| `memAvailableKb` | {'int': 4446} |
| `memTotalKb` | {'int': 4446} |
| `otherPssKb` | {'int': 4446} |
| `processes` | {'int': 4446} |
| `pssFallbackProcesses` | {'int': 4446} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
