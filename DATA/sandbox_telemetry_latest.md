# sandbox_telemetry_parse — 2026-12-10 15:06:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3760072 lines=8324
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8308 |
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
| `chromeBrowserPssKb` | {'int': 8308} |
| `chromeGpuPssKb` | {'int': 8308} |
| `chromeOtherPssKb` | {'int': 8308} |
| `chromeProcesses` | {'int': 8308} |
| `chromeProfiles` | {'int': 8308} |
| `chromeRendererMaxPssKb` | {'int': 8308} |
| `chromeRendererPssKb` | {'int': 8308} |
| `chromeRenderers` | {'int': 8308} |
| `chromeTabs` | {'int': 8308} |
| `chromeTabsProbedProfiles` | {'int': 8308} |
| `chromeUtilityPssKb` | {'int': 8308} |
| `desktopPssKb` | {'int': 8308} |
| `hostPssKb` | {'int': 8308} |
| `kind` | {'str': 8308} |
| `memAvailableKb` | {'int': 8308} |
| `memTotalKb` | {'int': 8308} |
| `otherPssKb` | {'int': 8308} |
| `processes` | {'int': 8308} |
| `pssFallbackProcesses` | {'int': 8308} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
