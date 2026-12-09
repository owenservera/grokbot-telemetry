# sandbox_telemetry_parse — 2026-12-09 11:25:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3200014 lines=7085
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7071 |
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
| `chromeBrowserPssKb` | {'int': 7071} |
| `chromeGpuPssKb` | {'int': 7071} |
| `chromeOtherPssKb` | {'int': 7071} |
| `chromeProcesses` | {'int': 7071} |
| `chromeProfiles` | {'int': 7071} |
| `chromeRendererMaxPssKb` | {'int': 7071} |
| `chromeRendererPssKb` | {'int': 7071} |
| `chromeRenderers` | {'int': 7071} |
| `chromeTabs` | {'int': 7071} |
| `chromeTabsProbedProfiles` | {'int': 7071} |
| `chromeUtilityPssKb` | {'int': 7071} |
| `desktopPssKb` | {'int': 7071} |
| `hostPssKb` | {'int': 7071} |
| `kind` | {'str': 7071} |
| `memAvailableKb` | {'int': 7071} |
| `memTotalKb` | {'int': 7071} |
| `otherPssKb` | {'int': 7071} |
| `processes` | {'int': 7071} |
| `pssFallbackProcesses` | {'int': 7071} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
