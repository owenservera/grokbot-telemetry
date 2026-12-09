# sandbox_telemetry_parse — 2026-12-09 02:18:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3020491 lines=6688
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6674 |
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
| `chromeBrowserPssKb` | {'int': 6674} |
| `chromeGpuPssKb` | {'int': 6674} |
| `chromeOtherPssKb` | {'int': 6674} |
| `chromeProcesses` | {'int': 6674} |
| `chromeProfiles` | {'int': 6674} |
| `chromeRendererMaxPssKb` | {'int': 6674} |
| `chromeRendererPssKb` | {'int': 6674} |
| `chromeRenderers` | {'int': 6674} |
| `chromeTabs` | {'int': 6674} |
| `chromeTabsProbedProfiles` | {'int': 6674} |
| `chromeUtilityPssKb` | {'int': 6674} |
| `desktopPssKb` | {'int': 6674} |
| `hostPssKb` | {'int': 6674} |
| `kind` | {'str': 6674} |
| `memAvailableKb` | {'int': 6674} |
| `memTotalKb` | {'int': 6674} |
| `otherPssKb` | {'int': 6674} |
| `processes` | {'int': 6674} |
| `pssFallbackProcesses` | {'int': 6674} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
