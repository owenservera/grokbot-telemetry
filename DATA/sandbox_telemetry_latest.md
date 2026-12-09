# sandbox_telemetry_parse — 2026-12-09 06:28:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3100527 lines=6865
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6851 |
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
| `chromeBrowserPssKb` | {'int': 6851} |
| `chromeGpuPssKb` | {'int': 6851} |
| `chromeOtherPssKb` | {'int': 6851} |
| `chromeProcesses` | {'int': 6851} |
| `chromeProfiles` | {'int': 6851} |
| `chromeRendererMaxPssKb` | {'int': 6851} |
| `chromeRendererPssKb` | {'int': 6851} |
| `chromeRenderers` | {'int': 6851} |
| `chromeTabs` | {'int': 6851} |
| `chromeTabsProbedProfiles` | {'int': 6851} |
| `chromeUtilityPssKb` | {'int': 6851} |
| `desktopPssKb` | {'int': 6851} |
| `hostPssKb` | {'int': 6851} |
| `kind` | {'str': 6851} |
| `memAvailableKb` | {'int': 6851} |
| `memTotalKb` | {'int': 6851} |
| `otherPssKb` | {'int': 6851} |
| `processes` | {'int': 6851} |
| `pssFallbackProcesses` | {'int': 6851} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
