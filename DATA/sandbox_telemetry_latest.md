# sandbox_telemetry_parse — 2026-12-11 01:00:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3961760 lines=8771
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8753 |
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
| `chromeBrowserPssKb` | {'int': 8753} |
| `chromeGpuPssKb` | {'int': 8753} |
| `chromeOtherPssKb` | {'int': 8753} |
| `chromeProcesses` | {'int': 8753} |
| `chromeProfiles` | {'int': 8753} |
| `chromeRendererMaxPssKb` | {'int': 8753} |
| `chromeRendererPssKb` | {'int': 8753} |
| `chromeRenderers` | {'int': 8753} |
| `chromeTabs` | {'int': 8753} |
| `chromeTabsProbedProfiles` | {'int': 8753} |
| `chromeUtilityPssKb` | {'int': 8753} |
| `desktopPssKb` | {'int': 8753} |
| `hostPssKb` | {'int': 8753} |
| `kind` | {'str': 8753} |
| `memAvailableKb` | {'int': 8753} |
| `memTotalKb` | {'int': 8753} |
| `otherPssKb` | {'int': 8753} |
| `processes` | {'int': 8753} |
| `pssFallbackProcesses` | {'int': 8753} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
