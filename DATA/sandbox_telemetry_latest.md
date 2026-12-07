# sandbox_telemetry_parse — 2026-12-07 23:26:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2470571 lines=5471
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5459 |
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
| `chromeBrowserPssKb` | {'int': 5459} |
| `chromeGpuPssKb` | {'int': 5459} |
| `chromeOtherPssKb` | {'int': 5459} |
| `chromeProcesses` | {'int': 5459} |
| `chromeProfiles` | {'int': 5459} |
| `chromeRendererMaxPssKb` | {'int': 5459} |
| `chromeRendererPssKb` | {'int': 5459} |
| `chromeRenderers` | {'int': 5459} |
| `chromeTabs` | {'int': 5459} |
| `chromeTabsProbedProfiles` | {'int': 5459} |
| `chromeUtilityPssKb` | {'int': 5459} |
| `desktopPssKb` | {'int': 5459} |
| `hostPssKb` | {'int': 5459} |
| `kind` | {'str': 5459} |
| `memAvailableKb` | {'int': 5459} |
| `memTotalKb` | {'int': 5459} |
| `otherPssKb` | {'int': 5459} |
| `processes` | {'int': 5459} |
| `pssFallbackProcesses` | {'int': 5459} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
