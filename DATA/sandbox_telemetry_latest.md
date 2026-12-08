# sandbox_telemetry_parse — 2026-12-08 22:41:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2948138 lines=6528
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6514 |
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
| `chromeBrowserPssKb` | {'int': 6514} |
| `chromeGpuPssKb` | {'int': 6514} |
| `chromeOtherPssKb` | {'int': 6514} |
| `chromeProcesses` | {'int': 6514} |
| `chromeProfiles` | {'int': 6514} |
| `chromeRendererMaxPssKb` | {'int': 6514} |
| `chromeRendererPssKb` | {'int': 6514} |
| `chromeRenderers` | {'int': 6514} |
| `chromeTabs` | {'int': 6514} |
| `chromeTabsProbedProfiles` | {'int': 6514} |
| `chromeUtilityPssKb` | {'int': 6514} |
| `desktopPssKb` | {'int': 6514} |
| `hostPssKb` | {'int': 6514} |
| `kind` | {'str': 6514} |
| `memAvailableKb` | {'int': 6514} |
| `memTotalKb` | {'int': 6514} |
| `otherPssKb` | {'int': 6514} |
| `processes` | {'int': 6514} |
| `pssFallbackProcesses` | {'int': 6514} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
