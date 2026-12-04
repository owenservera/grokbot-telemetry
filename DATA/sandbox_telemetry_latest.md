# sandbox_telemetry_parse — 2026-12-04 12:00:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=871587 lines=1937
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1925 |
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
| `chromeBrowserPssKb` | {'int': 1925} |
| `chromeGpuPssKb` | {'int': 1925} |
| `chromeOtherPssKb` | {'int': 1925} |
| `chromeProcesses` | {'int': 1925} |
| `chromeProfiles` | {'int': 1925} |
| `chromeRendererMaxPssKb` | {'int': 1925} |
| `chromeRendererPssKb` | {'int': 1925} |
| `chromeRenderers` | {'int': 1925} |
| `chromeTabs` | {'int': 1925} |
| `chromeTabsProbedProfiles` | {'int': 1925} |
| `chromeUtilityPssKb` | {'int': 1925} |
| `desktopPssKb` | {'int': 1925} |
| `hostPssKb` | {'int': 1925} |
| `kind` | {'str': 1925} |
| `memAvailableKb` | {'int': 1925} |
| `memTotalKb` | {'int': 1925} |
| `otherPssKb` | {'int': 1925} |
| `processes` | {'int': 1925} |
| `pssFallbackProcesses` | {'int': 1925} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
