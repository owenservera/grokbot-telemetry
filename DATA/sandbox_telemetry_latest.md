# sandbox_telemetry_parse — 2026-12-10 20:28:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3870722 lines=8570
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8552 |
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
| `chromeBrowserPssKb` | {'int': 8552} |
| `chromeGpuPssKb` | {'int': 8552} |
| `chromeOtherPssKb` | {'int': 8552} |
| `chromeProcesses` | {'int': 8552} |
| `chromeProfiles` | {'int': 8552} |
| `chromeRendererMaxPssKb` | {'int': 8552} |
| `chromeRendererPssKb` | {'int': 8552} |
| `chromeRenderers` | {'int': 8552} |
| `chromeTabs` | {'int': 8552} |
| `chromeTabsProbedProfiles` | {'int': 8552} |
| `chromeUtilityPssKb` | {'int': 8552} |
| `desktopPssKb` | {'int': 8552} |
| `hostPssKb` | {'int': 8552} |
| `kind` | {'str': 8552} |
| `memAvailableKb` | {'int': 8552} |
| `memTotalKb` | {'int': 8552} |
| `otherPssKb` | {'int': 8552} |
| `processes` | {'int': 8552} |
| `pssFallbackProcesses` | {'int': 8552} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
