# sandbox_telemetry_parse — 2026-12-01 10:50:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2279573 lines=5045
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5037 |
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
| `chromeBrowserPssKb` | {'int': 5037} |
| `chromeGpuPssKb` | {'int': 5037} |
| `chromeOtherPssKb` | {'int': 5037} |
| `chromeProcesses` | {'int': 5037} |
| `chromeProfiles` | {'int': 5037} |
| `chromeRendererMaxPssKb` | {'int': 5037} |
| `chromeRendererPssKb` | {'int': 5037} |
| `chromeRenderers` | {'int': 5037} |
| `chromeTabs` | {'int': 5037} |
| `chromeTabsProbedProfiles` | {'int': 5037} |
| `chromeUtilityPssKb` | {'int': 5037} |
| `desktopPssKb` | {'int': 5037} |
| `hostPssKb` | {'int': 5037} |
| `kind` | {'str': 5037} |
| `memAvailableKb` | {'int': 5037} |
| `memTotalKb` | {'int': 5037} |
| `otherPssKb` | {'int': 5037} |
| `processes` | {'int': 5037} |
| `pssFallbackProcesses` | {'int': 5037} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
