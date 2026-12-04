# sandbox_telemetry_parse — 2026-12-04 16:10:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=957522 lines=2127
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2115 |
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
| `chromeBrowserPssKb` | {'int': 2115} |
| `chromeGpuPssKb` | {'int': 2115} |
| `chromeOtherPssKb` | {'int': 2115} |
| `chromeProcesses` | {'int': 2115} |
| `chromeProfiles` | {'int': 2115} |
| `chromeRendererMaxPssKb` | {'int': 2115} |
| `chromeRendererPssKb` | {'int': 2115} |
| `chromeRenderers` | {'int': 2115} |
| `chromeTabs` | {'int': 2115} |
| `chromeTabsProbedProfiles` | {'int': 2115} |
| `chromeUtilityPssKb` | {'int': 2115} |
| `desktopPssKb` | {'int': 2115} |
| `hostPssKb` | {'int': 2115} |
| `kind` | {'str': 2115} |
| `memAvailableKb` | {'int': 2115} |
| `memTotalKb` | {'int': 2115} |
| `otherPssKb` | {'int': 2115} |
| `processes` | {'int': 2115} |
| `pssFallbackProcesses` | {'int': 2115} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
