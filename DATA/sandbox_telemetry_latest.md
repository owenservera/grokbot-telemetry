# sandbox_telemetry_parse — 2026-12-05 18:01:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1419195 lines=3148
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3136 |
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
| `chromeBrowserPssKb` | {'int': 3136} |
| `chromeGpuPssKb` | {'int': 3136} |
| `chromeOtherPssKb` | {'int': 3136} |
| `chromeProcesses` | {'int': 3136} |
| `chromeProfiles` | {'int': 3136} |
| `chromeRendererMaxPssKb` | {'int': 3136} |
| `chromeRendererPssKb` | {'int': 3136} |
| `chromeRenderers` | {'int': 3136} |
| `chromeTabs` | {'int': 3136} |
| `chromeTabsProbedProfiles` | {'int': 3136} |
| `chromeUtilityPssKb` | {'int': 3136} |
| `desktopPssKb` | {'int': 3136} |
| `hostPssKb` | {'int': 3136} |
| `kind` | {'str': 3136} |
| `memAvailableKb` | {'int': 3136} |
| `memTotalKb` | {'int': 3136} |
| `otherPssKb` | {'int': 3136} |
| `processes` | {'int': 3136} |
| `pssFallbackProcesses` | {'int': 3136} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
