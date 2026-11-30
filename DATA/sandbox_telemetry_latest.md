# sandbox_telemetry_parse — 2026-11-30 06:20:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1738129 lines=3848
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3840 |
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
| `chromeBrowserPssKb` | {'int': 3840} |
| `chromeGpuPssKb` | {'int': 3840} |
| `chromeOtherPssKb` | {'int': 3840} |
| `chromeProcesses` | {'int': 3840} |
| `chromeProfiles` | {'int': 3840} |
| `chromeRendererMaxPssKb` | {'int': 3840} |
| `chromeRendererPssKb` | {'int': 3840} |
| `chromeRenderers` | {'int': 3840} |
| `chromeTabs` | {'int': 3840} |
| `chromeTabsProbedProfiles` | {'int': 3840} |
| `chromeUtilityPssKb` | {'int': 3840} |
| `desktopPssKb` | {'int': 3840} |
| `hostPssKb` | {'int': 3840} |
| `kind` | {'str': 3840} |
| `memAvailableKb` | {'int': 3840} |
| `memTotalKb` | {'int': 3840} |
| `otherPssKb` | {'int': 3840} |
| `processes` | {'int': 3840} |
| `pssFallbackProcesses` | {'int': 3840} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
