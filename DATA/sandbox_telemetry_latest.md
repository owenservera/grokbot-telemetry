# sandbox_telemetry_parse — 2026-12-09 09:07:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3153429 lines=6982
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6968 |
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
| `chromeBrowserPssKb` | {'int': 6968} |
| `chromeGpuPssKb` | {'int': 6968} |
| `chromeOtherPssKb` | {'int': 6968} |
| `chromeProcesses` | {'int': 6968} |
| `chromeProfiles` | {'int': 6968} |
| `chromeRendererMaxPssKb` | {'int': 6968} |
| `chromeRendererPssKb` | {'int': 6968} |
| `chromeRenderers` | {'int': 6968} |
| `chromeTabs` | {'int': 6968} |
| `chromeTabsProbedProfiles` | {'int': 6968} |
| `chromeUtilityPssKb` | {'int': 6968} |
| `desktopPssKb` | {'int': 6968} |
| `hostPssKb` | {'int': 6968} |
| `kind` | {'str': 6968} |
| `memAvailableKb` | {'int': 6968} |
| `memTotalKb` | {'int': 6968} |
| `otherPssKb` | {'int': 6968} |
| `processes` | {'int': 6968} |
| `pssFallbackProcesses` | {'int': 6968} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
