# sandbox_telemetry_parse — 2026-12-06 04:19:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1617287 lines=3586
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3574 |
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
| `chromeBrowserPssKb` | {'int': 3574} |
| `chromeGpuPssKb` | {'int': 3574} |
| `chromeOtherPssKb` | {'int': 3574} |
| `chromeProcesses` | {'int': 3574} |
| `chromeProfiles` | {'int': 3574} |
| `chromeRendererMaxPssKb` | {'int': 3574} |
| `chromeRendererPssKb` | {'int': 3574} |
| `chromeRenderers` | {'int': 3574} |
| `chromeTabs` | {'int': 3574} |
| `chromeTabsProbedProfiles` | {'int': 3574} |
| `chromeUtilityPssKb` | {'int': 3574} |
| `desktopPssKb` | {'int': 3574} |
| `hostPssKb` | {'int': 3574} |
| `kind` | {'str': 3574} |
| `memAvailableKb` | {'int': 3574} |
| `memTotalKb` | {'int': 3574} |
| `otherPssKb` | {'int': 3574} |
| `processes` | {'int': 3574} |
| `pssFallbackProcesses` | {'int': 3574} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
