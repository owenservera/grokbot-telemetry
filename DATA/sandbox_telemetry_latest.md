# sandbox_telemetry_parse — 2026-12-09 17:33:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3325977 lines=7365
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7349 |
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
| `chromeBrowserPssKb` | {'int': 7349} |
| `chromeGpuPssKb` | {'int': 7349} |
| `chromeOtherPssKb` | {'int': 7349} |
| `chromeProcesses` | {'int': 7349} |
| `chromeProfiles` | {'int': 7349} |
| `chromeRendererMaxPssKb` | {'int': 7349} |
| `chromeRendererPssKb` | {'int': 7349} |
| `chromeRenderers` | {'int': 7349} |
| `chromeTabs` | {'int': 7349} |
| `chromeTabsProbedProfiles` | {'int': 7349} |
| `chromeUtilityPssKb` | {'int': 7349} |
| `desktopPssKb` | {'int': 7349} |
| `hostPssKb` | {'int': 7349} |
| `kind` | {'str': 7349} |
| `memAvailableKb` | {'int': 7349} |
| `memTotalKb` | {'int': 7349} |
| `otherPssKb` | {'int': 7349} |
| `processes` | {'int': 7349} |
| `pssFallbackProcesses` | {'int': 7349} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
