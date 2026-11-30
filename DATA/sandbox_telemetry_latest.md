# sandbox_telemetry_parse — 2026-11-30 16:30:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1941754 lines=4298
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4290 |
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
| `chromeBrowserPssKb` | {'int': 4290} |
| `chromeGpuPssKb` | {'int': 4290} |
| `chromeOtherPssKb` | {'int': 4290} |
| `chromeProcesses` | {'int': 4290} |
| `chromeProfiles` | {'int': 4290} |
| `chromeRendererMaxPssKb` | {'int': 4290} |
| `chromeRendererPssKb` | {'int': 4290} |
| `chromeRenderers` | {'int': 4290} |
| `chromeTabs` | {'int': 4290} |
| `chromeTabsProbedProfiles` | {'int': 4290} |
| `chromeUtilityPssKb` | {'int': 4290} |
| `desktopPssKb` | {'int': 4290} |
| `hostPssKb` | {'int': 4290} |
| `kind` | {'str': 4290} |
| `memAvailableKb` | {'int': 4290} |
| `memTotalKb` | {'int': 4290} |
| `otherPssKb` | {'int': 4290} |
| `processes` | {'int': 4290} |
| `pssFallbackProcesses` | {'int': 4290} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
