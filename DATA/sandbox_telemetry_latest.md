# sandbox_telemetry_parse — 2026-12-10 08:49:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3634162 lines=8046
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8030 |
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
| `chromeBrowserPssKb` | {'int': 8030} |
| `chromeGpuPssKb` | {'int': 8030} |
| `chromeOtherPssKb` | {'int': 8030} |
| `chromeProcesses` | {'int': 8030} |
| `chromeProfiles` | {'int': 8030} |
| `chromeRendererMaxPssKb` | {'int': 8030} |
| `chromeRendererPssKb` | {'int': 8030} |
| `chromeRenderers` | {'int': 8030} |
| `chromeTabs` | {'int': 8030} |
| `chromeTabsProbedProfiles` | {'int': 8030} |
| `chromeUtilityPssKb` | {'int': 8030} |
| `desktopPssKb` | {'int': 8030} |
| `hostPssKb` | {'int': 8030} |
| `kind` | {'str': 8030} |
| `memAvailableKb` | {'int': 8030} |
| `memTotalKb` | {'int': 8030} |
| `otherPssKb` | {'int': 8030} |
| `processes` | {'int': 8030} |
| `pssFallbackProcesses` | {'int': 8030} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
