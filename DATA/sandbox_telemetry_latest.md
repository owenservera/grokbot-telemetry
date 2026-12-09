# sandbox_telemetry_parse — 2026-12-09 22:25:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3414282 lines=7560
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7544 |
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
| `chromeBrowserPssKb` | {'int': 7544} |
| `chromeGpuPssKb` | {'int': 7544} |
| `chromeOtherPssKb` | {'int': 7544} |
| `chromeProcesses` | {'int': 7544} |
| `chromeProfiles` | {'int': 7544} |
| `chromeRendererMaxPssKb` | {'int': 7544} |
| `chromeRendererPssKb` | {'int': 7544} |
| `chromeRenderers` | {'int': 7544} |
| `chromeTabs` | {'int': 7544} |
| `chromeTabsProbedProfiles` | {'int': 7544} |
| `chromeUtilityPssKb` | {'int': 7544} |
| `desktopPssKb` | {'int': 7544} |
| `hostPssKb` | {'int': 7544} |
| `kind` | {'str': 7544} |
| `memAvailableKb` | {'int': 7544} |
| `memTotalKb` | {'int': 7544} |
| `otherPssKb` | {'int': 7544} |
| `processes` | {'int': 7544} |
| `pssFallbackProcesses` | {'int': 7544} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
