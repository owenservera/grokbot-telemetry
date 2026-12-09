# sandbox_telemetry_parse — 2026-12-09 15:24:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3278719 lines=7259
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7245 |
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
| `chromeBrowserPssKb` | {'int': 7245} |
| `chromeGpuPssKb` | {'int': 7245} |
| `chromeOtherPssKb` | {'int': 7245} |
| `chromeProcesses` | {'int': 7245} |
| `chromeProfiles` | {'int': 7245} |
| `chromeRendererMaxPssKb` | {'int': 7245} |
| `chromeRendererPssKb` | {'int': 7245} |
| `chromeRenderers` | {'int': 7245} |
| `chromeTabs` | {'int': 7245} |
| `chromeTabsProbedProfiles` | {'int': 7245} |
| `chromeUtilityPssKb` | {'int': 7245} |
| `desktopPssKb` | {'int': 7245} |
| `hostPssKb` | {'int': 7245} |
| `kind` | {'str': 7245} |
| `memAvailableKb` | {'int': 7245} |
| `memTotalKb` | {'int': 7245} |
| `otherPssKb` | {'int': 7245} |
| `processes` | {'int': 7245} |
| `pssFallbackProcesses` | {'int': 7245} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
