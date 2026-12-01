# sandbox_telemetry_parse — 2026-12-01 13:26:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2333836 lines=5165
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5157 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 5157} |
| `chromeGpuPssKb` | {'int': 5157} |
| `chromeOtherPssKb` | {'int': 5157} |
| `chromeProcesses` | {'int': 5157} |
| `chromeProfiles` | {'int': 5157} |
| `chromeRendererMaxPssKb` | {'int': 5157} |
| `chromeRendererPssKb` | {'int': 5157} |
| `chromeRenderers` | {'int': 5157} |
| `chromeTabs` | {'int': 5157} |
| `chromeTabsProbedProfiles` | {'int': 5157} |
| `chromeUtilityPssKb` | {'int': 5157} |
| `desktopPssKb` | {'int': 5157} |
| `hostPssKb` | {'int': 5157} |
| `kind` | {'str': 5157} |
| `memAvailableKb` | {'int': 5157} |
| `memTotalKb` | {'int': 5157} |
| `otherPssKb` | {'int': 5157} |
| `processes` | {'int': 5157} |
| `pssFallbackProcesses` | {'int': 5157} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
