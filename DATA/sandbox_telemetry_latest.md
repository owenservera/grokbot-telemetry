# sandbox_telemetry_parse — 2026-12-01 10:30:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2273697 lines=5032
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5024 |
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
| `chromeBrowserPssKb` | {'int': 5024} |
| `chromeGpuPssKb` | {'int': 5024} |
| `chromeOtherPssKb` | {'int': 5024} |
| `chromeProcesses` | {'int': 5024} |
| `chromeProfiles` | {'int': 5024} |
| `chromeRendererMaxPssKb` | {'int': 5024} |
| `chromeRendererPssKb` | {'int': 5024} |
| `chromeRenderers` | {'int': 5024} |
| `chromeTabs` | {'int': 5024} |
| `chromeTabsProbedProfiles` | {'int': 5024} |
| `chromeUtilityPssKb` | {'int': 5024} |
| `desktopPssKb` | {'int': 5024} |
| `hostPssKb` | {'int': 5024} |
| `kind` | {'str': 5024} |
| `memAvailableKb` | {'int': 5024} |
| `memTotalKb` | {'int': 5024} |
| `otherPssKb` | {'int': 5024} |
| `processes` | {'int': 5024} |
| `pssFallbackProcesses` | {'int': 5024} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
