# sandbox_telemetry_parse — 2026-12-09 11:29:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3201370 lines=7088
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7074 |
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
| `chromeBrowserPssKb` | {'int': 7074} |
| `chromeGpuPssKb` | {'int': 7074} |
| `chromeOtherPssKb` | {'int': 7074} |
| `chromeProcesses` | {'int': 7074} |
| `chromeProfiles` | {'int': 7074} |
| `chromeRendererMaxPssKb` | {'int': 7074} |
| `chromeRendererPssKb` | {'int': 7074} |
| `chromeRenderers` | {'int': 7074} |
| `chromeTabs` | {'int': 7074} |
| `chromeTabsProbedProfiles` | {'int': 7074} |
| `chromeUtilityPssKb` | {'int': 7074} |
| `desktopPssKb` | {'int': 7074} |
| `hostPssKb` | {'int': 7074} |
| `kind` | {'str': 7074} |
| `memAvailableKb` | {'int': 7074} |
| `memTotalKb` | {'int': 7074} |
| `otherPssKb` | {'int': 7074} |
| `processes` | {'int': 7074} |
| `pssFallbackProcesses` | {'int': 7074} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
