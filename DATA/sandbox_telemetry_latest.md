# sandbox_telemetry_parse — 2026-11-29 15:29:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1450782 lines=3213
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3205 |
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
| `chromeBrowserPssKb` | {'int': 3205} |
| `chromeGpuPssKb` | {'int': 3205} |
| `chromeOtherPssKb` | {'int': 3205} |
| `chromeProcesses` | {'int': 3205} |
| `chromeProfiles` | {'int': 3205} |
| `chromeRendererMaxPssKb` | {'int': 3205} |
| `chromeRendererPssKb` | {'int': 3205} |
| `chromeRenderers` | {'int': 3205} |
| `chromeTabs` | {'int': 3205} |
| `chromeTabsProbedProfiles` | {'int': 3205} |
| `chromeUtilityPssKb` | {'int': 3205} |
| `desktopPssKb` | {'int': 3205} |
| `hostPssKb` | {'int': 3205} |
| `kind` | {'str': 3205} |
| `memAvailableKb` | {'int': 3205} |
| `memTotalKb` | {'int': 3205} |
| `otherPssKb` | {'int': 3205} |
| `processes` | {'int': 3205} |
| `pssFallbackProcesses` | {'int': 3205} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
