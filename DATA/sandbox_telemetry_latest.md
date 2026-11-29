# sandbox_telemetry_parse — 2026-11-29 12:17:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1383353 lines=3064
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3056 |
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
| `chromeBrowserPssKb` | {'int': 3056} |
| `chromeGpuPssKb` | {'int': 3056} |
| `chromeOtherPssKb` | {'int': 3056} |
| `chromeProcesses` | {'int': 3056} |
| `chromeProfiles` | {'int': 3056} |
| `chromeRendererMaxPssKb` | {'int': 3056} |
| `chromeRendererPssKb` | {'int': 3056} |
| `chromeRenderers` | {'int': 3056} |
| `chromeTabs` | {'int': 3056} |
| `chromeTabsProbedProfiles` | {'int': 3056} |
| `chromeUtilityPssKb` | {'int': 3056} |
| `desktopPssKb` | {'int': 3056} |
| `hostPssKb` | {'int': 3056} |
| `kind` | {'str': 3056} |
| `memAvailableKb` | {'int': 3056} |
| `memTotalKb` | {'int': 3056} |
| `otherPssKb` | {'int': 3056} |
| `processes` | {'int': 3056} |
| `pssFallbackProcesses` | {'int': 3056} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
