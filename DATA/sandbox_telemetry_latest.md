# sandbox_telemetry_parse — 2026-11-29 04:59:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1223655 lines=2711
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2703 |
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
| `chromeBrowserPssKb` | {'int': 2703} |
| `chromeGpuPssKb` | {'int': 2703} |
| `chromeOtherPssKb` | {'int': 2703} |
| `chromeProcesses` | {'int': 2703} |
| `chromeProfiles` | {'int': 2703} |
| `chromeRendererMaxPssKb` | {'int': 2703} |
| `chromeRendererPssKb` | {'int': 2703} |
| `chromeRenderers` | {'int': 2703} |
| `chromeTabs` | {'int': 2703} |
| `chromeTabsProbedProfiles` | {'int': 2703} |
| `chromeUtilityPssKb` | {'int': 2703} |
| `desktopPssKb` | {'int': 2703} |
| `hostPssKb` | {'int': 2703} |
| `kind` | {'str': 2703} |
| `memAvailableKb` | {'int': 2703} |
| `memTotalKb` | {'int': 2703} |
| `otherPssKb` | {'int': 2703} |
| `processes` | {'int': 2703} |
| `pssFallbackProcesses` | {'int': 2703} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
