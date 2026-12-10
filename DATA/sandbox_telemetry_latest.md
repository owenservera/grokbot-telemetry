# sandbox_telemetry_parse — 2026-12-10 16:47:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3795546 lines=8404
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8386 |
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
| `chromeBrowserPssKb` | {'int': 8386} |
| `chromeGpuPssKb` | {'int': 8386} |
| `chromeOtherPssKb` | {'int': 8386} |
| `chromeProcesses` | {'int': 8386} |
| `chromeProfiles` | {'int': 8386} |
| `chromeRendererMaxPssKb` | {'int': 8386} |
| `chromeRendererPssKb` | {'int': 8386} |
| `chromeRenderers` | {'int': 8386} |
| `chromeTabs` | {'int': 8386} |
| `chromeTabsProbedProfiles` | {'int': 8386} |
| `chromeUtilityPssKb` | {'int': 8386} |
| `desktopPssKb` | {'int': 8386} |
| `hostPssKb` | {'int': 8386} |
| `kind` | {'str': 8386} |
| `memAvailableKb` | {'int': 8386} |
| `memTotalKb` | {'int': 8386} |
| `otherPssKb` | {'int': 8386} |
| `processes` | {'int': 8386} |
| `pssFallbackProcesses` | {'int': 8386} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
