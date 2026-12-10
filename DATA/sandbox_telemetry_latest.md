# sandbox_telemetry_parse — 2026-12-10 21:03:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3884311 lines=8600
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8582 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8582} |
| `chromeGpuPssKb` | {'int': 8582} |
| `chromeOtherPssKb` | {'int': 8582} |
| `chromeProcesses` | {'int': 8582} |
| `chromeProfiles` | {'int': 8582} |
| `chromeRendererMaxPssKb` | {'int': 8582} |
| `chromeRendererPssKb` | {'int': 8582} |
| `chromeRenderers` | {'int': 8582} |
| `chromeTabs` | {'int': 8582} |
| `chromeTabsProbedProfiles` | {'int': 8582} |
| `chromeUtilityPssKb` | {'int': 8582} |
| `desktopPssKb` | {'int': 8582} |
| `hostPssKb` | {'int': 8582} |
| `kind` | {'str': 8582} |
| `memAvailableKb` | {'int': 8582} |
| `memTotalKb` | {'int': 8582} |
| `otherPssKb` | {'int': 8582} |
| `processes` | {'int': 8582} |
| `pssFallbackProcesses` | {'int': 8582} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
