# sandbox_telemetry_parse — 2026-12-08 23:09:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2959454 lines=6553
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6539 |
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
| `chromeBrowserPssKb` | {'int': 6539} |
| `chromeGpuPssKb` | {'int': 6539} |
| `chromeOtherPssKb` | {'int': 6539} |
| `chromeProcesses` | {'int': 6539} |
| `chromeProfiles` | {'int': 6539} |
| `chromeRendererMaxPssKb` | {'int': 6539} |
| `chromeRendererPssKb` | {'int': 6539} |
| `chromeRenderers` | {'int': 6539} |
| `chromeTabs` | {'int': 6539} |
| `chromeTabsProbedProfiles` | {'int': 6539} |
| `chromeUtilityPssKb` | {'int': 6539} |
| `desktopPssKb` | {'int': 6539} |
| `hostPssKb` | {'int': 6539} |
| `kind` | {'str': 6539} |
| `memAvailableKb` | {'int': 6539} |
| `memTotalKb` | {'int': 6539} |
| `otherPssKb` | {'int': 6539} |
| `processes` | {'int': 6539} |
| `pssFallbackProcesses` | {'int': 6539} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
