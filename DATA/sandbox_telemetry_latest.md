# sandbox_telemetry_parse — 2026-12-08 02:03:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2530331 lines=5603
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5591 |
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
| `chromeBrowserPssKb` | {'int': 5591} |
| `chromeGpuPssKb` | {'int': 5591} |
| `chromeOtherPssKb` | {'int': 5591} |
| `chromeProcesses` | {'int': 5591} |
| `chromeProfiles` | {'int': 5591} |
| `chromeRendererMaxPssKb` | {'int': 5591} |
| `chromeRendererPssKb` | {'int': 5591} |
| `chromeRenderers` | {'int': 5591} |
| `chromeTabs` | {'int': 5591} |
| `chromeTabsProbedProfiles` | {'int': 5591} |
| `chromeUtilityPssKb` | {'int': 5591} |
| `desktopPssKb` | {'int': 5591} |
| `hostPssKb` | {'int': 5591} |
| `kind` | {'str': 5591} |
| `memAvailableKb` | {'int': 5591} |
| `memTotalKb` | {'int': 5591} |
| `otherPssKb` | {'int': 5591} |
| `processes` | {'int': 5591} |
| `pssFallbackProcesses` | {'int': 5591} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
