# sandbox_telemetry_parse — 2026-12-11 00:45:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3958137 lines=8763
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8745 |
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
| `chromeBrowserPssKb` | {'int': 8745} |
| `chromeGpuPssKb` | {'int': 8745} |
| `chromeOtherPssKb` | {'int': 8745} |
| `chromeProcesses` | {'int': 8745} |
| `chromeProfiles` | {'int': 8745} |
| `chromeRendererMaxPssKb` | {'int': 8745} |
| `chromeRendererPssKb` | {'int': 8745} |
| `chromeRenderers` | {'int': 8745} |
| `chromeTabs` | {'int': 8745} |
| `chromeTabsProbedProfiles` | {'int': 8745} |
| `chromeUtilityPssKb` | {'int': 8745} |
| `desktopPssKb` | {'int': 8745} |
| `hostPssKb` | {'int': 8745} |
| `kind` | {'str': 8745} |
| `memAvailableKb` | {'int': 8745} |
| `memTotalKb` | {'int': 8745} |
| `otherPssKb` | {'int': 8745} |
| `processes` | {'int': 8745} |
| `pssFallbackProcesses` | {'int': 8745} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
