# sandbox_telemetry_parse — 2026-12-04 22:43:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1082334 lines=2403
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2391 |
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
| `chromeBrowserPssKb` | {'int': 2391} |
| `chromeGpuPssKb` | {'int': 2391} |
| `chromeOtherPssKb` | {'int': 2391} |
| `chromeProcesses` | {'int': 2391} |
| `chromeProfiles` | {'int': 2391} |
| `chromeRendererMaxPssKb` | {'int': 2391} |
| `chromeRendererPssKb` | {'int': 2391} |
| `chromeRenderers` | {'int': 2391} |
| `chromeTabs` | {'int': 2391} |
| `chromeTabsProbedProfiles` | {'int': 2391} |
| `chromeUtilityPssKb` | {'int': 2391} |
| `desktopPssKb` | {'int': 2391} |
| `hostPssKb` | {'int': 2391} |
| `kind` | {'str': 2391} |
| `memAvailableKb` | {'int': 2391} |
| `memTotalKb` | {'int': 2391} |
| `otherPssKb` | {'int': 2391} |
| `processes` | {'int': 2391} |
| `pssFallbackProcesses` | {'int': 2391} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
