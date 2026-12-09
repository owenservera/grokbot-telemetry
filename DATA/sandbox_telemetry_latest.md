# sandbox_telemetry_parse — 2026-12-09 08:15:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3136250 lines=6944
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6930 |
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
| `chromeBrowserPssKb` | {'int': 6930} |
| `chromeGpuPssKb` | {'int': 6930} |
| `chromeOtherPssKb` | {'int': 6930} |
| `chromeProcesses` | {'int': 6930} |
| `chromeProfiles` | {'int': 6930} |
| `chromeRendererMaxPssKb` | {'int': 6930} |
| `chromeRendererPssKb` | {'int': 6930} |
| `chromeRenderers` | {'int': 6930} |
| `chromeTabs` | {'int': 6930} |
| `chromeTabsProbedProfiles` | {'int': 6930} |
| `chromeUtilityPssKb` | {'int': 6930} |
| `desktopPssKb` | {'int': 6930} |
| `hostPssKb` | {'int': 6930} |
| `kind` | {'str': 6930} |
| `memAvailableKb` | {'int': 6930} |
| `memTotalKb` | {'int': 6930} |
| `otherPssKb` | {'int': 6930} |
| `processes` | {'int': 6930} |
| `pssFallbackProcesses` | {'int': 6930} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
