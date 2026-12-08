# sandbox_telemetry_parse — 2026-12-08 14:21:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2788695 lines=6174
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6162 |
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
| `chromeBrowserPssKb` | {'int': 6162} |
| `chromeGpuPssKb` | {'int': 6162} |
| `chromeOtherPssKb` | {'int': 6162} |
| `chromeProcesses` | {'int': 6162} |
| `chromeProfiles` | {'int': 6162} |
| `chromeRendererMaxPssKb` | {'int': 6162} |
| `chromeRendererPssKb` | {'int': 6162} |
| `chromeRenderers` | {'int': 6162} |
| `chromeTabs` | {'int': 6162} |
| `chromeTabsProbedProfiles` | {'int': 6162} |
| `chromeUtilityPssKb` | {'int': 6162} |
| `desktopPssKb` | {'int': 6162} |
| `hostPssKb` | {'int': 6162} |
| `kind` | {'str': 6162} |
| `memAvailableKb` | {'int': 6162} |
| `memTotalKb` | {'int': 6162} |
| `otherPssKb` | {'int': 6162} |
| `processes` | {'int': 6162} |
| `pssFallbackProcesses` | {'int': 6162} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
