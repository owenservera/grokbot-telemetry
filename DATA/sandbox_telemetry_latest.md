# sandbox_telemetry_parse — 2026-12-08 11:16:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2725817 lines=6035
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6023 |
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
| `chromeBrowserPssKb` | {'int': 6023} |
| `chromeGpuPssKb` | {'int': 6023} |
| `chromeOtherPssKb` | {'int': 6023} |
| `chromeProcesses` | {'int': 6023} |
| `chromeProfiles` | {'int': 6023} |
| `chromeRendererMaxPssKb` | {'int': 6023} |
| `chromeRendererPssKb` | {'int': 6023} |
| `chromeRenderers` | {'int': 6023} |
| `chromeTabs` | {'int': 6023} |
| `chromeTabsProbedProfiles` | {'int': 6023} |
| `chromeUtilityPssKb` | {'int': 6023} |
| `desktopPssKb` | {'int': 6023} |
| `hostPssKb` | {'int': 6023} |
| `kind` | {'str': 6023} |
| `memAvailableKb` | {'int': 6023} |
| `memTotalKb` | {'int': 6023} |
| `otherPssKb` | {'int': 6023} |
| `processes` | {'int': 6023} |
| `pssFallbackProcesses` | {'int': 6023} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
