# sandbox_telemetry_parse — 2026-12-10 17:16:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3803695 lines=8422
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8404 |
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
| `chromeBrowserPssKb` | {'int': 8404} |
| `chromeGpuPssKb` | {'int': 8404} |
| `chromeOtherPssKb` | {'int': 8404} |
| `chromeProcesses` | {'int': 8404} |
| `chromeProfiles` | {'int': 8404} |
| `chromeRendererMaxPssKb` | {'int': 8404} |
| `chromeRendererPssKb` | {'int': 8404} |
| `chromeRenderers` | {'int': 8404} |
| `chromeTabs` | {'int': 8404} |
| `chromeTabsProbedProfiles` | {'int': 8404} |
| `chromeUtilityPssKb` | {'int': 8404} |
| `desktopPssKb` | {'int': 8404} |
| `hostPssKb` | {'int': 8404} |
| `kind` | {'str': 8404} |
| `memAvailableKb` | {'int': 8404} |
| `memTotalKb` | {'int': 8404} |
| `otherPssKb` | {'int': 8404} |
| `processes` | {'int': 8404} |
| `pssFallbackProcesses` | {'int': 8404} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
