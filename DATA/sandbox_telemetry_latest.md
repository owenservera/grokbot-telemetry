# sandbox_telemetry_parse — 2026-12-09 23:23:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3433288 lines=7602
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7586 |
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
| `chromeBrowserPssKb` | {'int': 7586} |
| `chromeGpuPssKb` | {'int': 7586} |
| `chromeOtherPssKb` | {'int': 7586} |
| `chromeProcesses` | {'int': 7586} |
| `chromeProfiles` | {'int': 7586} |
| `chromeRendererMaxPssKb` | {'int': 7586} |
| `chromeRendererPssKb` | {'int': 7586} |
| `chromeRenderers` | {'int': 7586} |
| `chromeTabs` | {'int': 7586} |
| `chromeTabsProbedProfiles` | {'int': 7586} |
| `chromeUtilityPssKb` | {'int': 7586} |
| `desktopPssKb` | {'int': 7586} |
| `hostPssKb` | {'int': 7586} |
| `kind` | {'str': 7586} |
| `memAvailableKb` | {'int': 7586} |
| `memTotalKb` | {'int': 7586} |
| `otherPssKb` | {'int': 7586} |
| `processes` | {'int': 7586} |
| `pssFallbackProcesses` | {'int': 7586} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
