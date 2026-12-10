# sandbox_telemetry_parse — 2026-12-10 16:31:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3789205 lines=8390
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8372 |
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
| `chromeBrowserPssKb` | {'int': 8372} |
| `chromeGpuPssKb` | {'int': 8372} |
| `chromeOtherPssKb` | {'int': 8372} |
| `chromeProcesses` | {'int': 8372} |
| `chromeProfiles` | {'int': 8372} |
| `chromeRendererMaxPssKb` | {'int': 8372} |
| `chromeRendererPssKb` | {'int': 8372} |
| `chromeRenderers` | {'int': 8372} |
| `chromeTabs` | {'int': 8372} |
| `chromeTabsProbedProfiles` | {'int': 8372} |
| `chromeUtilityPssKb` | {'int': 8372} |
| `desktopPssKb` | {'int': 8372} |
| `hostPssKb` | {'int': 8372} |
| `kind` | {'str': 8372} |
| `memAvailableKb` | {'int': 8372} |
| `memTotalKb` | {'int': 8372} |
| `otherPssKb` | {'int': 8372} |
| `processes` | {'int': 8372} |
| `pssFallbackProcesses` | {'int': 8372} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
