# sandbox_telemetry_parse — 2026-12-08 09:59:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2700492 lines=5979
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5967 |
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
| `chromeBrowserPssKb` | {'int': 5967} |
| `chromeGpuPssKb` | {'int': 5967} |
| `chromeOtherPssKb` | {'int': 5967} |
| `chromeProcesses` | {'int': 5967} |
| `chromeProfiles` | {'int': 5967} |
| `chromeRendererMaxPssKb` | {'int': 5967} |
| `chromeRendererPssKb` | {'int': 5967} |
| `chromeRenderers` | {'int': 5967} |
| `chromeTabs` | {'int': 5967} |
| `chromeTabsProbedProfiles` | {'int': 5967} |
| `chromeUtilityPssKb` | {'int': 5967} |
| `desktopPssKb` | {'int': 5967} |
| `hostPssKb` | {'int': 5967} |
| `kind` | {'str': 5967} |
| `memAvailableKb` | {'int': 5967} |
| `memTotalKb` | {'int': 5967} |
| `otherPssKb` | {'int': 5967} |
| `processes` | {'int': 5967} |
| `pssFallbackProcesses` | {'int': 5967} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
