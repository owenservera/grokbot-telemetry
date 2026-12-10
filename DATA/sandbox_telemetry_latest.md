# sandbox_telemetry_parse — 2026-12-10 19:45:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3854418 lines=8534
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8516 |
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
| `chromeBrowserPssKb` | {'int': 8516} |
| `chromeGpuPssKb` | {'int': 8516} |
| `chromeOtherPssKb` | {'int': 8516} |
| `chromeProcesses` | {'int': 8516} |
| `chromeProfiles` | {'int': 8516} |
| `chromeRendererMaxPssKb` | {'int': 8516} |
| `chromeRendererPssKb` | {'int': 8516} |
| `chromeRenderers` | {'int': 8516} |
| `chromeTabs` | {'int': 8516} |
| `chromeTabsProbedProfiles` | {'int': 8516} |
| `chromeUtilityPssKb` | {'int': 8516} |
| `desktopPssKb` | {'int': 8516} |
| `hostPssKb` | {'int': 8516} |
| `kind` | {'str': 8516} |
| `memAvailableKb` | {'int': 8516} |
| `memTotalKb` | {'int': 8516} |
| `otherPssKb` | {'int': 8516} |
| `processes` | {'int': 8516} |
| `pssFallbackProcesses` | {'int': 8516} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
