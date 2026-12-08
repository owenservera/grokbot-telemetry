# sandbox_telemetry_parse — 2026-12-08 20:10:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2898818 lines=6419
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6405 |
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
| `chromeBrowserPssKb` | {'int': 6405} |
| `chromeGpuPssKb` | {'int': 6405} |
| `chromeOtherPssKb` | {'int': 6405} |
| `chromeProcesses` | {'int': 6405} |
| `chromeProfiles` | {'int': 6405} |
| `chromeRendererMaxPssKb` | {'int': 6405} |
| `chromeRendererPssKb` | {'int': 6405} |
| `chromeRenderers` | {'int': 6405} |
| `chromeTabs` | {'int': 6405} |
| `chromeTabsProbedProfiles` | {'int': 6405} |
| `chromeUtilityPssKb` | {'int': 6405} |
| `desktopPssKb` | {'int': 6405} |
| `hostPssKb` | {'int': 6405} |
| `kind` | {'str': 6405} |
| `memAvailableKb` | {'int': 6405} |
| `memTotalKb` | {'int': 6405} |
| `otherPssKb` | {'int': 6405} |
| `processes` | {'int': 6405} |
| `pssFallbackProcesses` | {'int': 6405} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
