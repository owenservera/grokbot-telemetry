# sandbox_telemetry_parse — 2026-12-01 10:30:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2274149 lines=5033
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5025 |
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
| `chromeBrowserPssKb` | {'int': 5025} |
| `chromeGpuPssKb` | {'int': 5025} |
| `chromeOtherPssKb` | {'int': 5025} |
| `chromeProcesses` | {'int': 5025} |
| `chromeProfiles` | {'int': 5025} |
| `chromeRendererMaxPssKb` | {'int': 5025} |
| `chromeRendererPssKb` | {'int': 5025} |
| `chromeRenderers` | {'int': 5025} |
| `chromeTabs` | {'int': 5025} |
| `chromeTabsProbedProfiles` | {'int': 5025} |
| `chromeUtilityPssKb` | {'int': 5025} |
| `desktopPssKb` | {'int': 5025} |
| `hostPssKb` | {'int': 5025} |
| `kind` | {'str': 5025} |
| `memAvailableKb` | {'int': 5025} |
| `memTotalKb` | {'int': 5025} |
| `otherPssKb` | {'int': 5025} |
| `processes` | {'int': 5025} |
| `pssFallbackProcesses` | {'int': 5025} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
