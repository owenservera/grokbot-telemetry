# sandbox_telemetry_parse — 2026-12-09 06:32:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3102337 lines=6869
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6855 |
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
| `chromeBrowserPssKb` | {'int': 6855} |
| `chromeGpuPssKb` | {'int': 6855} |
| `chromeOtherPssKb` | {'int': 6855} |
| `chromeProcesses` | {'int': 6855} |
| `chromeProfiles` | {'int': 6855} |
| `chromeRendererMaxPssKb` | {'int': 6855} |
| `chromeRendererPssKb` | {'int': 6855} |
| `chromeRenderers` | {'int': 6855} |
| `chromeTabs` | {'int': 6855} |
| `chromeTabsProbedProfiles` | {'int': 6855} |
| `chromeUtilityPssKb` | {'int': 6855} |
| `desktopPssKb` | {'int': 6855} |
| `hostPssKb` | {'int': 6855} |
| `kind` | {'str': 6855} |
| `memAvailableKb` | {'int': 6855} |
| `memTotalKb` | {'int': 6855} |
| `otherPssKb` | {'int': 6855} |
| `processes` | {'int': 6855} |
| `pssFallbackProcesses` | {'int': 6855} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
