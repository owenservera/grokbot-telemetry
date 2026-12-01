# sandbox_telemetry_parse — 2026-12-01 07:26:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2215367 lines=4903
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4895 |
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
| `chromeBrowserPssKb` | {'int': 4895} |
| `chromeGpuPssKb` | {'int': 4895} |
| `chromeOtherPssKb` | {'int': 4895} |
| `chromeProcesses` | {'int': 4895} |
| `chromeProfiles` | {'int': 4895} |
| `chromeRendererMaxPssKb` | {'int': 4895} |
| `chromeRendererPssKb` | {'int': 4895} |
| `chromeRenderers` | {'int': 4895} |
| `chromeTabs` | {'int': 4895} |
| `chromeTabsProbedProfiles` | {'int': 4895} |
| `chromeUtilityPssKb` | {'int': 4895} |
| `desktopPssKb` | {'int': 4895} |
| `hostPssKb` | {'int': 4895} |
| `kind` | {'str': 4895} |
| `memAvailableKb` | {'int': 4895} |
| `memTotalKb` | {'int': 4895} |
| `otherPssKb` | {'int': 4895} |
| `processes` | {'int': 4895} |
| `pssFallbackProcesses` | {'int': 4895} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
