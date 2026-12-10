# sandbox_telemetry_parse — 2026-12-10 16:51:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3796904 lines=8407
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8389 |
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
| `chromeBrowserPssKb` | {'int': 8389} |
| `chromeGpuPssKb` | {'int': 8389} |
| `chromeOtherPssKb` | {'int': 8389} |
| `chromeProcesses` | {'int': 8389} |
| `chromeProfiles` | {'int': 8389} |
| `chromeRendererMaxPssKb` | {'int': 8389} |
| `chromeRendererPssKb` | {'int': 8389} |
| `chromeRenderers` | {'int': 8389} |
| `chromeTabs` | {'int': 8389} |
| `chromeTabsProbedProfiles` | {'int': 8389} |
| `chromeUtilityPssKb` | {'int': 8389} |
| `desktopPssKb` | {'int': 8389} |
| `hostPssKb` | {'int': 8389} |
| `kind` | {'str': 8389} |
| `memAvailableKb` | {'int': 8389} |
| `memTotalKb` | {'int': 8389} |
| `otherPssKb` | {'int': 8389} |
| `processes` | {'int': 8389} |
| `pssFallbackProcesses` | {'int': 8389} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
