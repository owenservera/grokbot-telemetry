# sandbox_telemetry_parse — 2026-12-10 08:21:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3624197 lines=8024
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8008 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 8008} |
| `chromeGpuPssKb` | {'int': 8008} |
| `chromeOtherPssKb` | {'int': 8008} |
| `chromeProcesses` | {'int': 8008} |
| `chromeProfiles` | {'int': 8008} |
| `chromeRendererMaxPssKb` | {'int': 8008} |
| `chromeRendererPssKb` | {'int': 8008} |
| `chromeRenderers` | {'int': 8008} |
| `chromeTabs` | {'int': 8008} |
| `chromeTabsProbedProfiles` | {'int': 8008} |
| `chromeUtilityPssKb` | {'int': 8008} |
| `desktopPssKb` | {'int': 8008} |
| `hostPssKb` | {'int': 8008} |
| `kind` | {'str': 8008} |
| `memAvailableKb` | {'int': 8008} |
| `memTotalKb` | {'int': 8008} |
| `otherPssKb` | {'int': 8008} |
| `processes` | {'int': 8008} |
| `pssFallbackProcesses` | {'int': 8008} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
