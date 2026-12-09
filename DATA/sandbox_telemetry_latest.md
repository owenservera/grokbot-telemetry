# sandbox_telemetry_parse — 2026-12-09 14:20:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3258357 lines=7214
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7200 |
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
| `chromeBrowserPssKb` | {'int': 7200} |
| `chromeGpuPssKb` | {'int': 7200} |
| `chromeOtherPssKb` | {'int': 7200} |
| `chromeProcesses` | {'int': 7200} |
| `chromeProfiles` | {'int': 7200} |
| `chromeRendererMaxPssKb` | {'int': 7200} |
| `chromeRendererPssKb` | {'int': 7200} |
| `chromeRenderers` | {'int': 7200} |
| `chromeTabs` | {'int': 7200} |
| `chromeTabsProbedProfiles` | {'int': 7200} |
| `chromeUtilityPssKb` | {'int': 7200} |
| `desktopPssKb` | {'int': 7200} |
| `hostPssKb` | {'int': 7200} |
| `kind` | {'str': 7200} |
| `memAvailableKb` | {'int': 7200} |
| `memTotalKb` | {'int': 7200} |
| `otherPssKb` | {'int': 7200} |
| `processes` | {'int': 7200} |
| `pssFallbackProcesses` | {'int': 7200} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
