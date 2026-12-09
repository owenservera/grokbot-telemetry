# sandbox_telemetry_parse — 2026-12-09 05:34:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3084253 lines=6829
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6815 |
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
| `chromeBrowserPssKb` | {'int': 6815} |
| `chromeGpuPssKb` | {'int': 6815} |
| `chromeOtherPssKb` | {'int': 6815} |
| `chromeProcesses` | {'int': 6815} |
| `chromeProfiles` | {'int': 6815} |
| `chromeRendererMaxPssKb` | {'int': 6815} |
| `chromeRendererPssKb` | {'int': 6815} |
| `chromeRenderers` | {'int': 6815} |
| `chromeTabs` | {'int': 6815} |
| `chromeTabsProbedProfiles` | {'int': 6815} |
| `chromeUtilityPssKb` | {'int': 6815} |
| `desktopPssKb` | {'int': 6815} |
| `hostPssKb` | {'int': 6815} |
| `kind` | {'str': 6815} |
| `memAvailableKb` | {'int': 6815} |
| `memTotalKb` | {'int': 6815} |
| `otherPssKb` | {'int': 6815} |
| `processes` | {'int': 6815} |
| `pssFallbackProcesses` | {'int': 6815} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
