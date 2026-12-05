# sandbox_telemetry_parse — 2026-12-05 14:29:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1355892 lines=3008
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2996 |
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
| `chromeBrowserPssKb` | {'int': 2996} |
| `chromeGpuPssKb` | {'int': 2996} |
| `chromeOtherPssKb` | {'int': 2996} |
| `chromeProcesses` | {'int': 2996} |
| `chromeProfiles` | {'int': 2996} |
| `chromeRendererMaxPssKb` | {'int': 2996} |
| `chromeRendererPssKb` | {'int': 2996} |
| `chromeRenderers` | {'int': 2996} |
| `chromeTabs` | {'int': 2996} |
| `chromeTabsProbedProfiles` | {'int': 2996} |
| `chromeUtilityPssKb` | {'int': 2996} |
| `desktopPssKb` | {'int': 2996} |
| `hostPssKb` | {'int': 2996} |
| `kind` | {'str': 2996} |
| `memAvailableKb` | {'int': 2996} |
| `memTotalKb` | {'int': 2996} |
| `otherPssKb` | {'int': 2996} |
| `processes` | {'int': 2996} |
| `pssFallbackProcesses` | {'int': 2996} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
