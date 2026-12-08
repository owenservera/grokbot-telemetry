# sandbox_telemetry_parse — 2026-12-08 19:38:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2888420 lines=6396
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6382 |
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
| `chromeBrowserPssKb` | {'int': 6382} |
| `chromeGpuPssKb` | {'int': 6382} |
| `chromeOtherPssKb` | {'int': 6382} |
| `chromeProcesses` | {'int': 6382} |
| `chromeProfiles` | {'int': 6382} |
| `chromeRendererMaxPssKb` | {'int': 6382} |
| `chromeRendererPssKb` | {'int': 6382} |
| `chromeRenderers` | {'int': 6382} |
| `chromeTabs` | {'int': 6382} |
| `chromeTabsProbedProfiles` | {'int': 6382} |
| `chromeUtilityPssKb` | {'int': 6382} |
| `desktopPssKb` | {'int': 6382} |
| `hostPssKb` | {'int': 6382} |
| `kind` | {'str': 6382} |
| `memAvailableKb` | {'int': 6382} |
| `memTotalKb` | {'int': 6382} |
| `otherPssKb` | {'int': 6382} |
| `processes` | {'int': 6382} |
| `pssFallbackProcesses` | {'int': 6382} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
