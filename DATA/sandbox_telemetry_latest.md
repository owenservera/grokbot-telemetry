# sandbox_telemetry_parse — 2026-12-10 20:57:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3881140 lines=8593
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8575 |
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
| `chromeBrowserPssKb` | {'int': 8575} |
| `chromeGpuPssKb` | {'int': 8575} |
| `chromeOtherPssKb` | {'int': 8575} |
| `chromeProcesses` | {'int': 8575} |
| `chromeProfiles` | {'int': 8575} |
| `chromeRendererMaxPssKb` | {'int': 8575} |
| `chromeRendererPssKb` | {'int': 8575} |
| `chromeRenderers` | {'int': 8575} |
| `chromeTabs` | {'int': 8575} |
| `chromeTabsProbedProfiles` | {'int': 8575} |
| `chromeUtilityPssKb` | {'int': 8575} |
| `desktopPssKb` | {'int': 8575} |
| `hostPssKb` | {'int': 8575} |
| `kind` | {'str': 8575} |
| `memAvailableKb` | {'int': 8575} |
| `memTotalKb` | {'int': 8575} |
| `otherPssKb` | {'int': 8575} |
| `processes` | {'int': 8575} |
| `pssFallbackProcesses` | {'int': 8575} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
