# sandbox_telemetry_parse — 2026-12-08 21:48:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2929127 lines=6486
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6472 |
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
| `chromeBrowserPssKb` | {'int': 6472} |
| `chromeGpuPssKb` | {'int': 6472} |
| `chromeOtherPssKb` | {'int': 6472} |
| `chromeProcesses` | {'int': 6472} |
| `chromeProfiles` | {'int': 6472} |
| `chromeRendererMaxPssKb` | {'int': 6472} |
| `chromeRendererPssKb` | {'int': 6472} |
| `chromeRenderers` | {'int': 6472} |
| `chromeTabs` | {'int': 6472} |
| `chromeTabsProbedProfiles` | {'int': 6472} |
| `chromeUtilityPssKb` | {'int': 6472} |
| `desktopPssKb` | {'int': 6472} |
| `hostPssKb` | {'int': 6472} |
| `kind` | {'str': 6472} |
| `memAvailableKb` | {'int': 6472} |
| `memTotalKb` | {'int': 6472} |
| `otherPssKb` | {'int': 6472} |
| `processes` | {'int': 6472} |
| `pssFallbackProcesses` | {'int': 6472} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
