# sandbox_telemetry_parse — 2026-11-30 00:42:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1633673 lines=3617
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3609 |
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
| `chromeBrowserPssKb` | {'int': 3609} |
| `chromeGpuPssKb` | {'int': 3609} |
| `chromeOtherPssKb` | {'int': 3609} |
| `chromeProcesses` | {'int': 3609} |
| `chromeProfiles` | {'int': 3609} |
| `chromeRendererMaxPssKb` | {'int': 3609} |
| `chromeRendererPssKb` | {'int': 3609} |
| `chromeRenderers` | {'int': 3609} |
| `chromeTabs` | {'int': 3609} |
| `chromeTabsProbedProfiles` | {'int': 3609} |
| `chromeUtilityPssKb` | {'int': 3609} |
| `desktopPssKb` | {'int': 3609} |
| `hostPssKb` | {'int': 3609} |
| `kind` | {'str': 3609} |
| `memAvailableKb` | {'int': 3609} |
| `memTotalKb` | {'int': 3609} |
| `otherPssKb` | {'int': 3609} |
| `processes` | {'int': 3609} |
| `pssFallbackProcesses` | {'int': 3609} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
