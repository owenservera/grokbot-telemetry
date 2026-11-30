# sandbox_telemetry_parse — 2026-11-30 16:37:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1944920 lines=4305
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4297 |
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
| `chromeBrowserPssKb` | {'int': 4297} |
| `chromeGpuPssKb` | {'int': 4297} |
| `chromeOtherPssKb` | {'int': 4297} |
| `chromeProcesses` | {'int': 4297} |
| `chromeProfiles` | {'int': 4297} |
| `chromeRendererMaxPssKb` | {'int': 4297} |
| `chromeRendererPssKb` | {'int': 4297} |
| `chromeRenderers` | {'int': 4297} |
| `chromeTabs` | {'int': 4297} |
| `chromeTabsProbedProfiles` | {'int': 4297} |
| `chromeUtilityPssKb` | {'int': 4297} |
| `desktopPssKb` | {'int': 4297} |
| `hostPssKb` | {'int': 4297} |
| `kind` | {'str': 4297} |
| `memAvailableKb` | {'int': 4297} |
| `memTotalKb` | {'int': 4297} |
| `otherPssKb` | {'int': 4297} |
| `processes` | {'int': 4297} |
| `pssFallbackProcesses` | {'int': 4297} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
