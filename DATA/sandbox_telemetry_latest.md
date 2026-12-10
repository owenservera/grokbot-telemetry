# sandbox_telemetry_parse — 2026-12-10 18:23:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3825433 lines=8470
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8452 |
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
| `chromeBrowserPssKb` | {'int': 8452} |
| `chromeGpuPssKb` | {'int': 8452} |
| `chromeOtherPssKb` | {'int': 8452} |
| `chromeProcesses` | {'int': 8452} |
| `chromeProfiles` | {'int': 8452} |
| `chromeRendererMaxPssKb` | {'int': 8452} |
| `chromeRendererPssKb` | {'int': 8452} |
| `chromeRenderers` | {'int': 8452} |
| `chromeTabs` | {'int': 8452} |
| `chromeTabsProbedProfiles` | {'int': 8452} |
| `chromeUtilityPssKb` | {'int': 8452} |
| `desktopPssKb` | {'int': 8452} |
| `hostPssKb` | {'int': 8452} |
| `kind` | {'str': 8452} |
| `memAvailableKb` | {'int': 8452} |
| `memTotalKb` | {'int': 8452} |
| `otherPssKb` | {'int': 8452} |
| `processes` | {'int': 8452} |
| `pssFallbackProcesses` | {'int': 8452} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
