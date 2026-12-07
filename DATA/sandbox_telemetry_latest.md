# sandbox_telemetry_parse — 2026-12-07 23:21:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2468307 lines=5466
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5454 |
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
| `chromeBrowserPssKb` | {'int': 5454} |
| `chromeGpuPssKb` | {'int': 5454} |
| `chromeOtherPssKb` | {'int': 5454} |
| `chromeProcesses` | {'int': 5454} |
| `chromeProfiles` | {'int': 5454} |
| `chromeRendererMaxPssKb` | {'int': 5454} |
| `chromeRendererPssKb` | {'int': 5454} |
| `chromeRenderers` | {'int': 5454} |
| `chromeTabs` | {'int': 5454} |
| `chromeTabsProbedProfiles` | {'int': 5454} |
| `chromeUtilityPssKb` | {'int': 5454} |
| `desktopPssKb` | {'int': 5454} |
| `hostPssKb` | {'int': 5454} |
| `kind` | {'str': 5454} |
| `memAvailableKb` | {'int': 5454} |
| `memTotalKb` | {'int': 5454} |
| `otherPssKb` | {'int': 5454} |
| `processes` | {'int': 5454} |
| `pssFallbackProcesses` | {'int': 5454} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
