# sandbox_telemetry_parse — 2026-12-08 18:54:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2872572 lines=6361
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6347 |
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
| `chromeBrowserPssKb` | {'int': 6347} |
| `chromeGpuPssKb` | {'int': 6347} |
| `chromeOtherPssKb` | {'int': 6347} |
| `chromeProcesses` | {'int': 6347} |
| `chromeProfiles` | {'int': 6347} |
| `chromeRendererMaxPssKb` | {'int': 6347} |
| `chromeRendererPssKb` | {'int': 6347} |
| `chromeRenderers` | {'int': 6347} |
| `chromeTabs` | {'int': 6347} |
| `chromeTabsProbedProfiles` | {'int': 6347} |
| `chromeUtilityPssKb` | {'int': 6347} |
| `desktopPssKb` | {'int': 6347} |
| `hostPssKb` | {'int': 6347} |
| `kind` | {'str': 6347} |
| `memAvailableKb` | {'int': 6347} |
| `memTotalKb` | {'int': 6347} |
| `otherPssKb` | {'int': 6347} |
| `processes` | {'int': 6347} |
| `pssFallbackProcesses` | {'int': 6347} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
