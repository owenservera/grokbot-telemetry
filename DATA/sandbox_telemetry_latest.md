# sandbox_telemetry_parse — 2026-12-09 04:24:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3059376 lines=6774
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6760 |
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
| `chromeBrowserPssKb` | {'int': 6760} |
| `chromeGpuPssKb` | {'int': 6760} |
| `chromeOtherPssKb` | {'int': 6760} |
| `chromeProcesses` | {'int': 6760} |
| `chromeProfiles` | {'int': 6760} |
| `chromeRendererMaxPssKb` | {'int': 6760} |
| `chromeRendererPssKb` | {'int': 6760} |
| `chromeRenderers` | {'int': 6760} |
| `chromeTabs` | {'int': 6760} |
| `chromeTabsProbedProfiles` | {'int': 6760} |
| `chromeUtilityPssKb` | {'int': 6760} |
| `desktopPssKb` | {'int': 6760} |
| `hostPssKb` | {'int': 6760} |
| `kind` | {'str': 6760} |
| `memAvailableKb` | {'int': 6760} |
| `memTotalKb` | {'int': 6760} |
| `otherPssKb` | {'int': 6760} |
| `processes` | {'int': 6760} |
| `pssFallbackProcesses` | {'int': 6760} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
