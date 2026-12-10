# sandbox_telemetry_parse — 2026-12-10 21:55:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3900162 lines=8635
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8617 |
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
| `chromeBrowserPssKb` | {'int': 8617} |
| `chromeGpuPssKb` | {'int': 8617} |
| `chromeOtherPssKb` | {'int': 8617} |
| `chromeProcesses` | {'int': 8617} |
| `chromeProfiles` | {'int': 8617} |
| `chromeRendererMaxPssKb` | {'int': 8617} |
| `chromeRendererPssKb` | {'int': 8617} |
| `chromeRenderers` | {'int': 8617} |
| `chromeTabs` | {'int': 8617} |
| `chromeTabsProbedProfiles` | {'int': 8617} |
| `chromeUtilityPssKb` | {'int': 8617} |
| `desktopPssKb` | {'int': 8617} |
| `hostPssKb` | {'int': 8617} |
| `kind` | {'str': 8617} |
| `memAvailableKb` | {'int': 8617} |
| `memTotalKb` | {'int': 8617} |
| `otherPssKb` | {'int': 8617} |
| `processes` | {'int': 8617} |
| `pssFallbackProcesses` | {'int': 8617} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
