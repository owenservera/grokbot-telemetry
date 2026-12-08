# sandbox_telemetry_parse — 2026-12-08 19:25:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2882532 lines=6383
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6369 |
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
| `chromeBrowserPssKb` | {'int': 6369} |
| `chromeGpuPssKb` | {'int': 6369} |
| `chromeOtherPssKb` | {'int': 6369} |
| `chromeProcesses` | {'int': 6369} |
| `chromeProfiles` | {'int': 6369} |
| `chromeRendererMaxPssKb` | {'int': 6369} |
| `chromeRendererPssKb` | {'int': 6369} |
| `chromeRenderers` | {'int': 6369} |
| `chromeTabs` | {'int': 6369} |
| `chromeTabsProbedProfiles` | {'int': 6369} |
| `chromeUtilityPssKb` | {'int': 6369} |
| `desktopPssKb` | {'int': 6369} |
| `hostPssKb` | {'int': 6369} |
| `kind` | {'str': 6369} |
| `memAvailableKb` | {'int': 6369} |
| `memTotalKb` | {'int': 6369} |
| `otherPssKb` | {'int': 6369} |
| `processes` | {'int': 6369} |
| `pssFallbackProcesses` | {'int': 6369} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
