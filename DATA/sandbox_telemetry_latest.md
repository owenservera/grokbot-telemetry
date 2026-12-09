# sandbox_telemetry_parse — 2026-12-09 22:27:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3415638 lines=7563
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7547 |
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
| `chromeBrowserPssKb` | {'int': 7547} |
| `chromeGpuPssKb` | {'int': 7547} |
| `chromeOtherPssKb` | {'int': 7547} |
| `chromeProcesses` | {'int': 7547} |
| `chromeProfiles` | {'int': 7547} |
| `chromeRendererMaxPssKb` | {'int': 7547} |
| `chromeRendererPssKb` | {'int': 7547} |
| `chromeRenderers` | {'int': 7547} |
| `chromeTabs` | {'int': 7547} |
| `chromeTabsProbedProfiles` | {'int': 7547} |
| `chromeUtilityPssKb` | {'int': 7547} |
| `desktopPssKb` | {'int': 7547} |
| `hostPssKb` | {'int': 7547} |
| `kind` | {'str': 7547} |
| `memAvailableKb` | {'int': 7547} |
| `memTotalKb` | {'int': 7547} |
| `otherPssKb` | {'int': 7547} |
| `processes` | {'int': 7547} |
| `pssFallbackProcesses` | {'int': 7547} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
