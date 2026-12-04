# sandbox_telemetry_parse — 2026-12-04 08:25:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=801943 lines=1783
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1771 |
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
| `chromeBrowserPssKb` | {'int': 1771} |
| `chromeGpuPssKb` | {'int': 1771} |
| `chromeOtherPssKb` | {'int': 1771} |
| `chromeProcesses` | {'int': 1771} |
| `chromeProfiles` | {'int': 1771} |
| `chromeRendererMaxPssKb` | {'int': 1771} |
| `chromeRendererPssKb` | {'int': 1771} |
| `chromeRenderers` | {'int': 1771} |
| `chromeTabs` | {'int': 1771} |
| `chromeTabsProbedProfiles` | {'int': 1771} |
| `chromeUtilityPssKb` | {'int': 1771} |
| `desktopPssKb` | {'int': 1771} |
| `hostPssKb` | {'int': 1771} |
| `kind` | {'str': 1771} |
| `memAvailableKb` | {'int': 1771} |
| `memTotalKb` | {'int': 1771} |
| `otherPssKb` | {'int': 1771} |
| `processes` | {'int': 1771} |
| `pssFallbackProcesses` | {'int': 1771} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
