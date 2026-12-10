# sandbox_telemetry_parse — 2026-12-10 07:15:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3600646 lines=7972
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7956 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7956} |
| `chromeGpuPssKb` | {'int': 7956} |
| `chromeOtherPssKb` | {'int': 7956} |
| `chromeProcesses` | {'int': 7956} |
| `chromeProfiles` | {'int': 7956} |
| `chromeRendererMaxPssKb` | {'int': 7956} |
| `chromeRendererPssKb` | {'int': 7956} |
| `chromeRenderers` | {'int': 7956} |
| `chromeTabs` | {'int': 7956} |
| `chromeTabsProbedProfiles` | {'int': 7956} |
| `chromeUtilityPssKb` | {'int': 7956} |
| `desktopPssKb` | {'int': 7956} |
| `hostPssKb` | {'int': 7956} |
| `kind` | {'str': 7956} |
| `memAvailableKb` | {'int': 7956} |
| `memTotalKb` | {'int': 7956} |
| `otherPssKb` | {'int': 7956} |
| `processes` | {'int': 7956} |
| `pssFallbackProcesses` | {'int': 7956} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
