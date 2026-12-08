# sandbox_telemetry_parse — 2026-12-08 07:06:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2643038 lines=5852
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5840 |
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
| `chromeBrowserPssKb` | {'int': 5840} |
| `chromeGpuPssKb` | {'int': 5840} |
| `chromeOtherPssKb` | {'int': 5840} |
| `chromeProcesses` | {'int': 5840} |
| `chromeProfiles` | {'int': 5840} |
| `chromeRendererMaxPssKb` | {'int': 5840} |
| `chromeRendererPssKb` | {'int': 5840} |
| `chromeRenderers` | {'int': 5840} |
| `chromeTabs` | {'int': 5840} |
| `chromeTabsProbedProfiles` | {'int': 5840} |
| `chromeUtilityPssKb` | {'int': 5840} |
| `desktopPssKb` | {'int': 5840} |
| `hostPssKb` | {'int': 5840} |
| `kind` | {'str': 5840} |
| `memAvailableKb` | {'int': 5840} |
| `memTotalKb` | {'int': 5840} |
| `otherPssKb` | {'int': 5840} |
| `processes` | {'int': 5840} |
| `pssFallbackProcesses` | {'int': 5840} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
