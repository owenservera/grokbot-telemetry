# sandbox_telemetry_parse — 2026-12-08 15:00:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2801814 lines=6203
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6191 |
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
| `chromeBrowserPssKb` | {'int': 6191} |
| `chromeGpuPssKb` | {'int': 6191} |
| `chromeOtherPssKb` | {'int': 6191} |
| `chromeProcesses` | {'int': 6191} |
| `chromeProfiles` | {'int': 6191} |
| `chromeRendererMaxPssKb` | {'int': 6191} |
| `chromeRendererPssKb` | {'int': 6191} |
| `chromeRenderers` | {'int': 6191} |
| `chromeTabs` | {'int': 6191} |
| `chromeTabsProbedProfiles` | {'int': 6191} |
| `chromeUtilityPssKb` | {'int': 6191} |
| `desktopPssKb` | {'int': 6191} |
| `hostPssKb` | {'int': 6191} |
| `kind` | {'str': 6191} |
| `memAvailableKb` | {'int': 6191} |
| `memTotalKb` | {'int': 6191} |
| `otherPssKb` | {'int': 6191} |
| `processes` | {'int': 6191} |
| `pssFallbackProcesses` | {'int': 6191} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
