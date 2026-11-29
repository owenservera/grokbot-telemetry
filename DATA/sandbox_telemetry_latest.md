# sandbox_telemetry_parse — 2026-11-29 09:43:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1329540 lines=2945
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2937 |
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
| `chromeBrowserPssKb` | {'int': 2937} |
| `chromeGpuPssKb` | {'int': 2937} |
| `chromeOtherPssKb` | {'int': 2937} |
| `chromeProcesses` | {'int': 2937} |
| `chromeProfiles` | {'int': 2937} |
| `chromeRendererMaxPssKb` | {'int': 2937} |
| `chromeRendererPssKb` | {'int': 2937} |
| `chromeRenderers` | {'int': 2937} |
| `chromeTabs` | {'int': 2937} |
| `chromeTabsProbedProfiles` | {'int': 2937} |
| `chromeUtilityPssKb` | {'int': 2937} |
| `desktopPssKb` | {'int': 2937} |
| `hostPssKb` | {'int': 2937} |
| `kind` | {'str': 2937} |
| `memAvailableKb` | {'int': 2937} |
| `memTotalKb` | {'int': 2937} |
| `otherPssKb` | {'int': 2937} |
| `processes` | {'int': 2937} |
| `pssFallbackProcesses` | {'int': 2937} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
