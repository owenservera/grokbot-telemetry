# sandbox_telemetry_parse — 2026-12-05 20:11:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1458550 lines=3235
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3223 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 3223} |
| `chromeGpuPssKb` | {'int': 3223} |
| `chromeOtherPssKb` | {'int': 3223} |
| `chromeProcesses` | {'int': 3223} |
| `chromeProfiles` | {'int': 3223} |
| `chromeRendererMaxPssKb` | {'int': 3223} |
| `chromeRendererPssKb` | {'int': 3223} |
| `chromeRenderers` | {'int': 3223} |
| `chromeTabs` | {'int': 3223} |
| `chromeTabsProbedProfiles` | {'int': 3223} |
| `chromeUtilityPssKb` | {'int': 3223} |
| `desktopPssKb` | {'int': 3223} |
| `hostPssKb` | {'int': 3223} |
| `kind` | {'str': 3223} |
| `memAvailableKb` | {'int': 3223} |
| `memTotalKb` | {'int': 3223} |
| `otherPssKb` | {'int': 3223} |
| `processes` | {'int': 3223} |
| `pssFallbackProcesses` | {'int': 3223} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
