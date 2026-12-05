# sandbox_telemetry_parse — 2026-12-05 17:35:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1412867 lines=3134
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3122 |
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
| `chromeBrowserPssKb` | {'int': 3122} |
| `chromeGpuPssKb` | {'int': 3122} |
| `chromeOtherPssKb` | {'int': 3122} |
| `chromeProcesses` | {'int': 3122} |
| `chromeProfiles` | {'int': 3122} |
| `chromeRendererMaxPssKb` | {'int': 3122} |
| `chromeRendererPssKb` | {'int': 3122} |
| `chromeRenderers` | {'int': 3122} |
| `chromeTabs` | {'int': 3122} |
| `chromeTabsProbedProfiles` | {'int': 3122} |
| `chromeUtilityPssKb` | {'int': 3122} |
| `desktopPssKb` | {'int': 3122} |
| `hostPssKb` | {'int': 3122} |
| `kind` | {'str': 3122} |
| `memAvailableKb` | {'int': 3122} |
| `memTotalKb` | {'int': 3122} |
| `otherPssKb` | {'int': 3122} |
| `processes` | {'int': 3122} |
| `pssFallbackProcesses` | {'int': 3122} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
