# sandbox_telemetry_parse — 2026-12-11 00:42:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3957232 lines=8761
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8743 |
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
| `chromeBrowserPssKb` | {'int': 8743} |
| `chromeGpuPssKb` | {'int': 8743} |
| `chromeOtherPssKb` | {'int': 8743} |
| `chromeProcesses` | {'int': 8743} |
| `chromeProfiles` | {'int': 8743} |
| `chromeRendererMaxPssKb` | {'int': 8743} |
| `chromeRendererPssKb` | {'int': 8743} |
| `chromeRenderers` | {'int': 8743} |
| `chromeTabs` | {'int': 8743} |
| `chromeTabsProbedProfiles` | {'int': 8743} |
| `chromeUtilityPssKb` | {'int': 8743} |
| `desktopPssKb` | {'int': 8743} |
| `hostPssKb` | {'int': 8743} |
| `kind` | {'str': 8743} |
| `memAvailableKb` | {'int': 8743} |
| `memTotalKb` | {'int': 8743} |
| `otherPssKb` | {'int': 8743} |
| `processes` | {'int': 8743} |
| `pssFallbackProcesses` | {'int': 8743} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
