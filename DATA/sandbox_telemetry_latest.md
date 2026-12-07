# sandbox_telemetry_parse — 2026-12-07 02:34:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2046227 lines=4534
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4522 |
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
| `chromeBrowserPssKb` | {'int': 4522} |
| `chromeGpuPssKb` | {'int': 4522} |
| `chromeOtherPssKb` | {'int': 4522} |
| `chromeProcesses` | {'int': 4522} |
| `chromeProfiles` | {'int': 4522} |
| `chromeRendererMaxPssKb` | {'int': 4522} |
| `chromeRendererPssKb` | {'int': 4522} |
| `chromeRenderers` | {'int': 4522} |
| `chromeTabs` | {'int': 4522} |
| `chromeTabsProbedProfiles` | {'int': 4522} |
| `chromeUtilityPssKb` | {'int': 4522} |
| `desktopPssKb` | {'int': 4522} |
| `hostPssKb` | {'int': 4522} |
| `kind` | {'str': 4522} |
| `memAvailableKb` | {'int': 4522} |
| `memTotalKb` | {'int': 4522} |
| `otherPssKb` | {'int': 4522} |
| `processes` | {'int': 4522} |
| `pssFallbackProcesses` | {'int': 4522} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
