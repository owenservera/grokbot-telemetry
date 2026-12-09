# sandbox_telemetry_parse — 2026-12-09 09:24:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3159759 lines=6996
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6982 |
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
| `chromeBrowserPssKb` | {'int': 6982} |
| `chromeGpuPssKb` | {'int': 6982} |
| `chromeOtherPssKb` | {'int': 6982} |
| `chromeProcesses` | {'int': 6982} |
| `chromeProfiles` | {'int': 6982} |
| `chromeRendererMaxPssKb` | {'int': 6982} |
| `chromeRendererPssKb` | {'int': 6982} |
| `chromeRenderers` | {'int': 6982} |
| `chromeTabs` | {'int': 6982} |
| `chromeTabsProbedProfiles` | {'int': 6982} |
| `chromeUtilityPssKb` | {'int': 6982} |
| `desktopPssKb` | {'int': 6982} |
| `hostPssKb` | {'int': 6982} |
| `kind` | {'str': 6982} |
| `memAvailableKb` | {'int': 6982} |
| `memTotalKb` | {'int': 6982} |
| `otherPssKb` | {'int': 6982} |
| `processes` | {'int': 6982} |
| `pssFallbackProcesses` | {'int': 6982} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
