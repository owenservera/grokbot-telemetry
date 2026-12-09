# sandbox_telemetry_parse — 2026-12-09 02:52:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3033153 lines=6716
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6702 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6702} |
| `chromeGpuPssKb` | {'int': 6702} |
| `chromeOtherPssKb` | {'int': 6702} |
| `chromeProcesses` | {'int': 6702} |
| `chromeProfiles` | {'int': 6702} |
| `chromeRendererMaxPssKb` | {'int': 6702} |
| `chromeRendererPssKb` | {'int': 6702} |
| `chromeRenderers` | {'int': 6702} |
| `chromeTabs` | {'int': 6702} |
| `chromeTabsProbedProfiles` | {'int': 6702} |
| `chromeUtilityPssKb` | {'int': 6702} |
| `desktopPssKb` | {'int': 6702} |
| `hostPssKb` | {'int': 6702} |
| `kind` | {'str': 6702} |
| `memAvailableKb` | {'int': 6702} |
| `memTotalKb` | {'int': 6702} |
| `otherPssKb` | {'int': 6702} |
| `processes` | {'int': 6702} |
| `pssFallbackProcesses` | {'int': 6702} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
