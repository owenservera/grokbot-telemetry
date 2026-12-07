# sandbox_telemetry_parse — 2026-12-07 11:18:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2227830 lines=4935
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4923 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 4923} |
| `chromeGpuPssKb` | {'int': 4923} |
| `chromeOtherPssKb` | {'int': 4923} |
| `chromeProcesses` | {'int': 4923} |
| `chromeProfiles` | {'int': 4923} |
| `chromeRendererMaxPssKb` | {'int': 4923} |
| `chromeRendererPssKb` | {'int': 4923} |
| `chromeRenderers` | {'int': 4923} |
| `chromeTabs` | {'int': 4923} |
| `chromeTabsProbedProfiles` | {'int': 4923} |
| `chromeUtilityPssKb` | {'int': 4923} |
| `desktopPssKb` | {'int': 4923} |
| `hostPssKb` | {'int': 4923} |
| `kind` | {'str': 4923} |
| `memAvailableKb` | {'int': 4923} |
| `memTotalKb` | {'int': 4923} |
| `otherPssKb` | {'int': 4923} |
| `processes` | {'int': 4923} |
| `pssFallbackProcesses` | {'int': 4923} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
