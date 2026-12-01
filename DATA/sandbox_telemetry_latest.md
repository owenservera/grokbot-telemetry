# sandbox_telemetry_parse — 2026-12-01 05:49:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2188694 lines=4844
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4836 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 4836} |
| `chromeGpuPssKb` | {'int': 4836} |
| `chromeOtherPssKb` | {'int': 4836} |
| `chromeProcesses` | {'int': 4836} |
| `chromeProfiles` | {'int': 4836} |
| `chromeRendererMaxPssKb` | {'int': 4836} |
| `chromeRendererPssKb` | {'int': 4836} |
| `chromeRenderers` | {'int': 4836} |
| `chromeTabs` | {'int': 4836} |
| `chromeTabsProbedProfiles` | {'int': 4836} |
| `chromeUtilityPssKb` | {'int': 4836} |
| `desktopPssKb` | {'int': 4836} |
| `hostPssKb` | {'int': 4836} |
| `kind` | {'str': 4836} |
| `memAvailableKb` | {'int': 4836} |
| `memTotalKb` | {'int': 4836} |
| `otherPssKb` | {'int': 4836} |
| `processes` | {'int': 4836} |
| `pssFallbackProcesses` | {'int': 4836} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
