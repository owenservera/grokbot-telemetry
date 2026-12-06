# sandbox_telemetry_parse — 2026-12-06 03:12:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1593758 lines=3534
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3522 |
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
| `chromeBrowserPssKb` | {'int': 3522} |
| `chromeGpuPssKb` | {'int': 3522} |
| `chromeOtherPssKb` | {'int': 3522} |
| `chromeProcesses` | {'int': 3522} |
| `chromeProfiles` | {'int': 3522} |
| `chromeRendererMaxPssKb` | {'int': 3522} |
| `chromeRendererPssKb` | {'int': 3522} |
| `chromeRenderers` | {'int': 3522} |
| `chromeTabs` | {'int': 3522} |
| `chromeTabsProbedProfiles` | {'int': 3522} |
| `chromeUtilityPssKb` | {'int': 3522} |
| `desktopPssKb` | {'int': 3522} |
| `hostPssKb` | {'int': 3522} |
| `kind` | {'str': 3522} |
| `memAvailableKb` | {'int': 3522} |
| `memTotalKb` | {'int': 3522} |
| `otherPssKb` | {'int': 3522} |
| `processes` | {'int': 3522} |
| `pssFallbackProcesses` | {'int': 3522} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
