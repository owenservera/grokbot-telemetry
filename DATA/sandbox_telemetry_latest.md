# sandbox_telemetry_parse — 2026-12-04 14:14:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=916818 lines=2037
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2025 |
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
| `chromeBrowserPssKb` | {'int': 2025} |
| `chromeGpuPssKb` | {'int': 2025} |
| `chromeOtherPssKb` | {'int': 2025} |
| `chromeProcesses` | {'int': 2025} |
| `chromeProfiles` | {'int': 2025} |
| `chromeRendererMaxPssKb` | {'int': 2025} |
| `chromeRendererPssKb` | {'int': 2025} |
| `chromeRenderers` | {'int': 2025} |
| `chromeTabs` | {'int': 2025} |
| `chromeTabsProbedProfiles` | {'int': 2025} |
| `chromeUtilityPssKb` | {'int': 2025} |
| `desktopPssKb` | {'int': 2025} |
| `hostPssKb` | {'int': 2025} |
| `kind` | {'str': 2025} |
| `memAvailableKb` | {'int': 2025} |
| `memTotalKb` | {'int': 2025} |
| `otherPssKb` | {'int': 2025} |
| `processes` | {'int': 2025} |
| `pssFallbackProcesses` | {'int': 2025} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
