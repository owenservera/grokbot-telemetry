# sandbox_telemetry_parse — 2026-12-07 22:18:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2445665 lines=5416
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5404 |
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
| `chromeBrowserPssKb` | {'int': 5404} |
| `chromeGpuPssKb` | {'int': 5404} |
| `chromeOtherPssKb` | {'int': 5404} |
| `chromeProcesses` | {'int': 5404} |
| `chromeProfiles` | {'int': 5404} |
| `chromeRendererMaxPssKb` | {'int': 5404} |
| `chromeRendererPssKb` | {'int': 5404} |
| `chromeRenderers` | {'int': 5404} |
| `chromeTabs` | {'int': 5404} |
| `chromeTabsProbedProfiles` | {'int': 5404} |
| `chromeUtilityPssKb` | {'int': 5404} |
| `desktopPssKb` | {'int': 5404} |
| `hostPssKb` | {'int': 5404} |
| `kind` | {'str': 5404} |
| `memAvailableKb` | {'int': 5404} |
| `memTotalKb` | {'int': 5404} |
| `otherPssKb` | {'int': 5404} |
| `processes` | {'int': 5404} |
| `pssFallbackProcesses` | {'int': 5404} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
