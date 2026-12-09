# sandbox_telemetry_parse — 2026-12-09 03:22:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3043101 lines=6738
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6724 |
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
| `chromeBrowserPssKb` | {'int': 6724} |
| `chromeGpuPssKb` | {'int': 6724} |
| `chromeOtherPssKb` | {'int': 6724} |
| `chromeProcesses` | {'int': 6724} |
| `chromeProfiles` | {'int': 6724} |
| `chromeRendererMaxPssKb` | {'int': 6724} |
| `chromeRendererPssKb` | {'int': 6724} |
| `chromeRenderers` | {'int': 6724} |
| `chromeTabs` | {'int': 6724} |
| `chromeTabsProbedProfiles` | {'int': 6724} |
| `chromeUtilityPssKb` | {'int': 6724} |
| `desktopPssKb` | {'int': 6724} |
| `hostPssKb` | {'int': 6724} |
| `kind` | {'str': 6724} |
| `memAvailableKb` | {'int': 6724} |
| `memTotalKb` | {'int': 6724} |
| `otherPssKb` | {'int': 6724} |
| `processes` | {'int': 6724} |
| `pssFallbackProcesses` | {'int': 6724} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
