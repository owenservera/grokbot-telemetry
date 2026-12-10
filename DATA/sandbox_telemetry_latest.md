# sandbox_telemetry_parse — 2026-12-10 07:05:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3597022 lines=7964
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7948 |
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
| `chromeBrowserPssKb` | {'int': 7948} |
| `chromeGpuPssKb` | {'int': 7948} |
| `chromeOtherPssKb` | {'int': 7948} |
| `chromeProcesses` | {'int': 7948} |
| `chromeProfiles` | {'int': 7948} |
| `chromeRendererMaxPssKb` | {'int': 7948} |
| `chromeRendererPssKb` | {'int': 7948} |
| `chromeRenderers` | {'int': 7948} |
| `chromeTabs` | {'int': 7948} |
| `chromeTabsProbedProfiles` | {'int': 7948} |
| `chromeUtilityPssKb` | {'int': 7948} |
| `desktopPssKb` | {'int': 7948} |
| `hostPssKb` | {'int': 7948} |
| `kind` | {'str': 7948} |
| `memAvailableKb` | {'int': 7948} |
| `memTotalKb` | {'int': 7948} |
| `otherPssKb` | {'int': 7948} |
| `processes` | {'int': 7948} |
| `pssFallbackProcesses` | {'int': 7948} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
