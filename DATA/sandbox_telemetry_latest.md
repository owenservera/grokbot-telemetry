# sandbox_telemetry_parse — 2026-12-09 18:25:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3340926 lines=7398
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7382 |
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
| `chromeBrowserPssKb` | {'int': 7382} |
| `chromeGpuPssKb` | {'int': 7382} |
| `chromeOtherPssKb` | {'int': 7382} |
| `chromeProcesses` | {'int': 7382} |
| `chromeProfiles` | {'int': 7382} |
| `chromeRendererMaxPssKb` | {'int': 7382} |
| `chromeRendererPssKb` | {'int': 7382} |
| `chromeRenderers` | {'int': 7382} |
| `chromeTabs` | {'int': 7382} |
| `chromeTabsProbedProfiles` | {'int': 7382} |
| `chromeUtilityPssKb` | {'int': 7382} |
| `desktopPssKb` | {'int': 7382} |
| `hostPssKb` | {'int': 7382} |
| `kind` | {'str': 7382} |
| `memAvailableKb` | {'int': 7382} |
| `memTotalKb` | {'int': 7382} |
| `otherPssKb` | {'int': 7382} |
| `processes` | {'int': 7382} |
| `pssFallbackProcesses` | {'int': 7382} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
