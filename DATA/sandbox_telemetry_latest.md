# sandbox_telemetry_parse — 2026-11-30 21:54:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2042630 lines=4521
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4513 |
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
| `chromeBrowserPssKb` | {'int': 4513} |
| `chromeGpuPssKb` | {'int': 4513} |
| `chromeOtherPssKb` | {'int': 4513} |
| `chromeProcesses` | {'int': 4513} |
| `chromeProfiles` | {'int': 4513} |
| `chromeRendererMaxPssKb` | {'int': 4513} |
| `chromeRendererPssKb` | {'int': 4513} |
| `chromeRenderers` | {'int': 4513} |
| `chromeTabs` | {'int': 4513} |
| `chromeTabsProbedProfiles` | {'int': 4513} |
| `chromeUtilityPssKb` | {'int': 4513} |
| `desktopPssKb` | {'int': 4513} |
| `hostPssKb` | {'int': 4513} |
| `kind` | {'str': 4513} |
| `memAvailableKb` | {'int': 4513} |
| `memTotalKb` | {'int': 4513} |
| `otherPssKb` | {'int': 4513} |
| `processes` | {'int': 4513} |
| `pssFallbackProcesses` | {'int': 4513} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
