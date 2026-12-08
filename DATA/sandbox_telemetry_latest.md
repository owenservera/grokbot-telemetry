# sandbox_telemetry_parse — 2026-12-08 22:50:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2950850 lines=6534
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6520 |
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
| `chromeBrowserPssKb` | {'int': 6520} |
| `chromeGpuPssKb` | {'int': 6520} |
| `chromeOtherPssKb` | {'int': 6520} |
| `chromeProcesses` | {'int': 6520} |
| `chromeProfiles` | {'int': 6520} |
| `chromeRendererMaxPssKb` | {'int': 6520} |
| `chromeRendererPssKb` | {'int': 6520} |
| `chromeRenderers` | {'int': 6520} |
| `chromeTabs` | {'int': 6520} |
| `chromeTabsProbedProfiles` | {'int': 6520} |
| `chromeUtilityPssKb` | {'int': 6520} |
| `desktopPssKb` | {'int': 6520} |
| `hostPssKb` | {'int': 6520} |
| `kind` | {'str': 6520} |
| `memAvailableKb` | {'int': 6520} |
| `memTotalKb` | {'int': 6520} |
| `otherPssKb` | {'int': 6520} |
| `processes` | {'int': 6520} |
| `pssFallbackProcesses` | {'int': 6520} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
