# sandbox_telemetry_parse — 2026-12-09 01:19:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3001501 lines=6646
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6632 |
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
| `chromeBrowserPssKb` | {'int': 6632} |
| `chromeGpuPssKb` | {'int': 6632} |
| `chromeOtherPssKb` | {'int': 6632} |
| `chromeProcesses` | {'int': 6632} |
| `chromeProfiles` | {'int': 6632} |
| `chromeRendererMaxPssKb` | {'int': 6632} |
| `chromeRendererPssKb` | {'int': 6632} |
| `chromeRenderers` | {'int': 6632} |
| `chromeTabs` | {'int': 6632} |
| `chromeTabsProbedProfiles` | {'int': 6632} |
| `chromeUtilityPssKb` | {'int': 6632} |
| `desktopPssKb` | {'int': 6632} |
| `hostPssKb` | {'int': 6632} |
| `kind` | {'str': 6632} |
| `memAvailableKb` | {'int': 6632} |
| `memTotalKb` | {'int': 6632} |
| `otherPssKb` | {'int': 6632} |
| `processes` | {'int': 6632} |
| `pssFallbackProcesses` | {'int': 6632} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
