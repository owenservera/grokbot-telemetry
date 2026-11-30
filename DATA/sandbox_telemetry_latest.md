# sandbox_telemetry_parse — 2026-12-01 00:35:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2091463 lines=4629
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4621 |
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
| `chromeBrowserPssKb` | {'int': 4621} |
| `chromeGpuPssKb` | {'int': 4621} |
| `chromeOtherPssKb` | {'int': 4621} |
| `chromeProcesses` | {'int': 4621} |
| `chromeProfiles` | {'int': 4621} |
| `chromeRendererMaxPssKb` | {'int': 4621} |
| `chromeRendererPssKb` | {'int': 4621} |
| `chromeRenderers` | {'int': 4621} |
| `chromeTabs` | {'int': 4621} |
| `chromeTabsProbedProfiles` | {'int': 4621} |
| `chromeUtilityPssKb` | {'int': 4621} |
| `desktopPssKb` | {'int': 4621} |
| `hostPssKb` | {'int': 4621} |
| `kind` | {'str': 4621} |
| `memAvailableKb` | {'int': 4621} |
| `memTotalKb` | {'int': 4621} |
| `otherPssKb` | {'int': 4621} |
| `processes` | {'int': 4621} |
| `pssFallbackProcesses` | {'int': 4621} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
