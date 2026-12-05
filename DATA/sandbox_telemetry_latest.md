# sandbox_telemetry_parse — 2026-12-05 01:56:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1138390 lines=2527
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2515 |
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
| `chromeBrowserPssKb` | {'int': 2515} |
| `chromeGpuPssKb` | {'int': 2515} |
| `chromeOtherPssKb` | {'int': 2515} |
| `chromeProcesses` | {'int': 2515} |
| `chromeProfiles` | {'int': 2515} |
| `chromeRendererMaxPssKb` | {'int': 2515} |
| `chromeRendererPssKb` | {'int': 2515} |
| `chromeRenderers` | {'int': 2515} |
| `chromeTabs` | {'int': 2515} |
| `chromeTabsProbedProfiles` | {'int': 2515} |
| `chromeUtilityPssKb` | {'int': 2515} |
| `desktopPssKb` | {'int': 2515} |
| `hostPssKb` | {'int': 2515} |
| `kind` | {'str': 2515} |
| `memAvailableKb` | {'int': 2515} |
| `memTotalKb` | {'int': 2515} |
| `otherPssKb` | {'int': 2515} |
| `processes` | {'int': 2515} |
| `pssFallbackProcesses` | {'int': 2515} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
