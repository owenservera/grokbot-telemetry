# sandbox_telemetry_parse — 2026-12-10 23:13:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3924167 lines=8688
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8670 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8670} |
| `chromeGpuPssKb` | {'int': 8670} |
| `chromeOtherPssKb` | {'int': 8670} |
| `chromeProcesses` | {'int': 8670} |
| `chromeProfiles` | {'int': 8670} |
| `chromeRendererMaxPssKb` | {'int': 8670} |
| `chromeRendererPssKb` | {'int': 8670} |
| `chromeRenderers` | {'int': 8670} |
| `chromeTabs` | {'int': 8670} |
| `chromeTabsProbedProfiles` | {'int': 8670} |
| `chromeUtilityPssKb` | {'int': 8670} |
| `desktopPssKb` | {'int': 8670} |
| `hostPssKb` | {'int': 8670} |
| `kind` | {'str': 8670} |
| `memAvailableKb` | {'int': 8670} |
| `memTotalKb` | {'int': 8670} |
| `otherPssKb` | {'int': 8670} |
| `processes` | {'int': 8670} |
| `pssFallbackProcesses` | {'int': 8670} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
