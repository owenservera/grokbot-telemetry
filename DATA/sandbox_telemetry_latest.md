# sandbox_telemetry_parse — 2026-12-01 19:49:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2446164 lines=5415
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5405 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5405} |
| `chromeGpuPssKb` | {'int': 5405} |
| `chromeOtherPssKb` | {'int': 5405} |
| `chromeProcesses` | {'int': 5405} |
| `chromeProfiles` | {'int': 5405} |
| `chromeRendererMaxPssKb` | {'int': 5405} |
| `chromeRendererPssKb` | {'int': 5405} |
| `chromeRenderers` | {'int': 5405} |
| `chromeTabs` | {'int': 5405} |
| `chromeTabsProbedProfiles` | {'int': 5405} |
| `chromeUtilityPssKb` | {'int': 5405} |
| `desktopPssKb` | {'int': 5405} |
| `hostPssKb` | {'int': 5405} |
| `kind` | {'str': 5405} |
| `memAvailableKb` | {'int': 5405} |
| `memTotalKb` | {'int': 5405} |
| `otherPssKb` | {'int': 5405} |
| `processes` | {'int': 5405} |
| `pssFallbackProcesses` | {'int': 5405} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
