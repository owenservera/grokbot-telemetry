# sandbox_telemetry_parse — 2026-12-06 02:05:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1577030 lines=3497
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3485 |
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
| `chromeBrowserPssKb` | {'int': 3485} |
| `chromeGpuPssKb` | {'int': 3485} |
| `chromeOtherPssKb` | {'int': 3485} |
| `chromeProcesses` | {'int': 3485} |
| `chromeProfiles` | {'int': 3485} |
| `chromeRendererMaxPssKb` | {'int': 3485} |
| `chromeRendererPssKb` | {'int': 3485} |
| `chromeRenderers` | {'int': 3485} |
| `chromeTabs` | {'int': 3485} |
| `chromeTabsProbedProfiles` | {'int': 3485} |
| `chromeUtilityPssKb` | {'int': 3485} |
| `desktopPssKb` | {'int': 3485} |
| `hostPssKb` | {'int': 3485} |
| `kind` | {'str': 3485} |
| `memAvailableKb` | {'int': 3485} |
| `memTotalKb` | {'int': 3485} |
| `otherPssKb` | {'int': 3485} |
| `processes` | {'int': 3485} |
| `pssFallbackProcesses` | {'int': 3485} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
