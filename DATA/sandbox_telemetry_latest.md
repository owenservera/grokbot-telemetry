# sandbox_telemetry_parse — 2026-12-10 21:00:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3882499 lines=8596
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8578 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8578} |
| `chromeGpuPssKb` | {'int': 8578} |
| `chromeOtherPssKb` | {'int': 8578} |
| `chromeProcesses` | {'int': 8578} |
| `chromeProfiles` | {'int': 8578} |
| `chromeRendererMaxPssKb` | {'int': 8578} |
| `chromeRendererPssKb` | {'int': 8578} |
| `chromeRenderers` | {'int': 8578} |
| `chromeTabs` | {'int': 8578} |
| `chromeTabsProbedProfiles` | {'int': 8578} |
| `chromeUtilityPssKb` | {'int': 8578} |
| `desktopPssKb` | {'int': 8578} |
| `hostPssKb` | {'int': 8578} |
| `kind` | {'str': 8578} |
| `memAvailableKb` | {'int': 8578} |
| `memTotalKb` | {'int': 8578} |
| `otherPssKb` | {'int': 8578} |
| `processes` | {'int': 8578} |
| `pssFallbackProcesses` | {'int': 8578} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
