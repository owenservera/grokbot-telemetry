# sandbox_telemetry_parse — 2026-12-05 15:41:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1377143 lines=3055
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3043 |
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
| `chromeBrowserPssKb` | {'int': 3043} |
| `chromeGpuPssKb` | {'int': 3043} |
| `chromeOtherPssKb` | {'int': 3043} |
| `chromeProcesses` | {'int': 3043} |
| `chromeProfiles` | {'int': 3043} |
| `chromeRendererMaxPssKb` | {'int': 3043} |
| `chromeRendererPssKb` | {'int': 3043} |
| `chromeRenderers` | {'int': 3043} |
| `chromeTabs` | {'int': 3043} |
| `chromeTabsProbedProfiles` | {'int': 3043} |
| `chromeUtilityPssKb` | {'int': 3043} |
| `desktopPssKb` | {'int': 3043} |
| `hostPssKb` | {'int': 3043} |
| `kind` | {'str': 3043} |
| `memAvailableKb` | {'int': 3043} |
| `memTotalKb` | {'int': 3043} |
| `otherPssKb` | {'int': 3043} |
| `processes` | {'int': 3043} |
| `pssFallbackProcesses` | {'int': 3043} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
