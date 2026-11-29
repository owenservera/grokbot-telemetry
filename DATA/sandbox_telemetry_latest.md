# sandbox_telemetry_parse — 2026-11-29 13:43:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1412305 lines=3128
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3120 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 3120} |
| `chromeGpuPssKb` | {'int': 3120} |
| `chromeOtherPssKb` | {'int': 3120} |
| `chromeProcesses` | {'int': 3120} |
| `chromeProfiles` | {'int': 3120} |
| `chromeRendererMaxPssKb` | {'int': 3120} |
| `chromeRendererPssKb` | {'int': 3120} |
| `chromeRenderers` | {'int': 3120} |
| `chromeTabs` | {'int': 3120} |
| `chromeTabsProbedProfiles` | {'int': 3120} |
| `chromeUtilityPssKb` | {'int': 3120} |
| `desktopPssKb` | {'int': 3120} |
| `hostPssKb` | {'int': 3120} |
| `kind` | {'str': 3120} |
| `memAvailableKb` | {'int': 3120} |
| `memTotalKb` | {'int': 3120} |
| `otherPssKb` | {'int': 3120} |
| `processes` | {'int': 3120} |
| `pssFallbackProcesses` | {'int': 3120} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
