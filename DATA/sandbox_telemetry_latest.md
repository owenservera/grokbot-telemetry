# sandbox_telemetry_parse — 2026-12-01 19:28:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2441644 lines=5405
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5395 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5395} |
| `chromeGpuPssKb` | {'int': 5395} |
| `chromeOtherPssKb` | {'int': 5395} |
| `chromeProcesses` | {'int': 5395} |
| `chromeProfiles` | {'int': 5395} |
| `chromeRendererMaxPssKb` | {'int': 5395} |
| `chromeRendererPssKb` | {'int': 5395} |
| `chromeRenderers` | {'int': 5395} |
| `chromeTabs` | {'int': 5395} |
| `chromeTabsProbedProfiles` | {'int': 5395} |
| `chromeUtilityPssKb` | {'int': 5395} |
| `desktopPssKb` | {'int': 5395} |
| `hostPssKb` | {'int': 5395} |
| `kind` | {'str': 5395} |
| `memAvailableKb` | {'int': 5395} |
| `memTotalKb` | {'int': 5395} |
| `otherPssKb` | {'int': 5395} |
| `processes` | {'int': 5395} |
| `pssFallbackProcesses` | {'int': 5395} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
