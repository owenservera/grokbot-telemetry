# sandbox_telemetry_parse — 2026-12-07 16:02:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2325205 lines=5150
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5138 |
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
| `chromeBrowserPssKb` | {'int': 5138} |
| `chromeGpuPssKb` | {'int': 5138} |
| `chromeOtherPssKb` | {'int': 5138} |
| `chromeProcesses` | {'int': 5138} |
| `chromeProfiles` | {'int': 5138} |
| `chromeRendererMaxPssKb` | {'int': 5138} |
| `chromeRendererPssKb` | {'int': 5138} |
| `chromeRenderers` | {'int': 5138} |
| `chromeTabs` | {'int': 5138} |
| `chromeTabsProbedProfiles` | {'int': 5138} |
| `chromeUtilityPssKb` | {'int': 5138} |
| `desktopPssKb` | {'int': 5138} |
| `hostPssKb` | {'int': 5138} |
| `kind` | {'str': 5138} |
| `memAvailableKb` | {'int': 5138} |
| `memTotalKb` | {'int': 5138} |
| `otherPssKb` | {'int': 5138} |
| `processes` | {'int': 5138} |
| `pssFallbackProcesses` | {'int': 5138} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
