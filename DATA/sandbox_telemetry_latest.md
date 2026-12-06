# sandbox_telemetry_parse — 2026-12-06 12:21:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1764744 lines=3912
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3900 |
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
| `chromeBrowserPssKb` | {'int': 3900} |
| `chromeGpuPssKb` | {'int': 3900} |
| `chromeOtherPssKb` | {'int': 3900} |
| `chromeProcesses` | {'int': 3900} |
| `chromeProfiles` | {'int': 3900} |
| `chromeRendererMaxPssKb` | {'int': 3900} |
| `chromeRendererPssKb` | {'int': 3900} |
| `chromeRenderers` | {'int': 3900} |
| `chromeTabs` | {'int': 3900} |
| `chromeTabsProbedProfiles` | {'int': 3900} |
| `chromeUtilityPssKb` | {'int': 3900} |
| `desktopPssKb` | {'int': 3900} |
| `hostPssKb` | {'int': 3900} |
| `kind` | {'str': 3900} |
| `memAvailableKb` | {'int': 3900} |
| `memTotalKb` | {'int': 3900} |
| `otherPssKb` | {'int': 3900} |
| `processes` | {'int': 3900} |
| `pssFallbackProcesses` | {'int': 3900} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
