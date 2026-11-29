# sandbox_telemetry_parse — 2026-11-29 11:56:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1376571 lines=3049
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3041 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 3041} |
| `chromeGpuPssKb` | {'int': 3041} |
| `chromeOtherPssKb` | {'int': 3041} |
| `chromeProcesses` | {'int': 3041} |
| `chromeProfiles` | {'int': 3041} |
| `chromeRendererMaxPssKb` | {'int': 3041} |
| `chromeRendererPssKb` | {'int': 3041} |
| `chromeRenderers` | {'int': 3041} |
| `chromeTabs` | {'int': 3041} |
| `chromeTabsProbedProfiles` | {'int': 3041} |
| `chromeUtilityPssKb` | {'int': 3041} |
| `desktopPssKb` | {'int': 3041} |
| `hostPssKb` | {'int': 3041} |
| `kind` | {'str': 3041} |
| `memAvailableKb` | {'int': 3041} |
| `memTotalKb` | {'int': 3041} |
| `otherPssKb` | {'int': 3041} |
| `processes` | {'int': 3041} |
| `pssFallbackProcesses` | {'int': 3041} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
