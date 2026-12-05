# sandbox_telemetry_parse — 2026-12-05 16:00:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1383923 lines=3070
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3058 |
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
| `chromeBrowserPssKb` | {'int': 3058} |
| `chromeGpuPssKb` | {'int': 3058} |
| `chromeOtherPssKb` | {'int': 3058} |
| `chromeProcesses` | {'int': 3058} |
| `chromeProfiles` | {'int': 3058} |
| `chromeRendererMaxPssKb` | {'int': 3058} |
| `chromeRendererPssKb` | {'int': 3058} |
| `chromeRenderers` | {'int': 3058} |
| `chromeTabs` | {'int': 3058} |
| `chromeTabsProbedProfiles` | {'int': 3058} |
| `chromeUtilityPssKb` | {'int': 3058} |
| `desktopPssKb` | {'int': 3058} |
| `hostPssKb` | {'int': 3058} |
| `kind` | {'str': 3058} |
| `memAvailableKb` | {'int': 3058} |
| `memTotalKb` | {'int': 3058} |
| `otherPssKb` | {'int': 3058} |
| `processes` | {'int': 3058} |
| `pssFallbackProcesses` | {'int': 3058} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
