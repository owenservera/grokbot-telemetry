# sandbox_telemetry_parse — 2026-12-09 10:08:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3173324 lines=7026
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7012 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 7012} |
| `chromeGpuPssKb` | {'int': 7012} |
| `chromeOtherPssKb` | {'int': 7012} |
| `chromeProcesses` | {'int': 7012} |
| `chromeProfiles` | {'int': 7012} |
| `chromeRendererMaxPssKb` | {'int': 7012} |
| `chromeRendererPssKb` | {'int': 7012} |
| `chromeRenderers` | {'int': 7012} |
| `chromeTabs` | {'int': 7012} |
| `chromeTabsProbedProfiles` | {'int': 7012} |
| `chromeUtilityPssKb` | {'int': 7012} |
| `desktopPssKb` | {'int': 7012} |
| `hostPssKb` | {'int': 7012} |
| `kind` | {'str': 7012} |
| `memAvailableKb` | {'int': 7012} |
| `memTotalKb` | {'int': 7012} |
| `otherPssKb` | {'int': 7012} |
| `processes` | {'int': 7012} |
| `pssFallbackProcesses` | {'int': 7012} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
