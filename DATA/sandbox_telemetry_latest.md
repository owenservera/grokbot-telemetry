# sandbox_telemetry_parse — 2026-12-05 00:21:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1111720 lines=2468
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2456 |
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
| `chromeBrowserPssKb` | {'int': 2456} |
| `chromeGpuPssKb` | {'int': 2456} |
| `chromeOtherPssKb` | {'int': 2456} |
| `chromeProcesses` | {'int': 2456} |
| `chromeProfiles` | {'int': 2456} |
| `chromeRendererMaxPssKb` | {'int': 2456} |
| `chromeRendererPssKb` | {'int': 2456} |
| `chromeRenderers` | {'int': 2456} |
| `chromeTabs` | {'int': 2456} |
| `chromeTabsProbedProfiles` | {'int': 2456} |
| `chromeUtilityPssKb` | {'int': 2456} |
| `desktopPssKb` | {'int': 2456} |
| `hostPssKb` | {'int': 2456} |
| `kind` | {'str': 2456} |
| `memAvailableKb` | {'int': 2456} |
| `memTotalKb` | {'int': 2456} |
| `otherPssKb` | {'int': 2456} |
| `processes` | {'int': 2456} |
| `pssFallbackProcesses` | {'int': 2456} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
