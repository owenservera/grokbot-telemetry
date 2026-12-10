# sandbox_telemetry_parse — 2026-12-10 21:23:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3892010 lines=8617
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8599 |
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
| `chromeBrowserPssKb` | {'int': 8599} |
| `chromeGpuPssKb` | {'int': 8599} |
| `chromeOtherPssKb` | {'int': 8599} |
| `chromeProcesses` | {'int': 8599} |
| `chromeProfiles` | {'int': 8599} |
| `chromeRendererMaxPssKb` | {'int': 8599} |
| `chromeRendererPssKb` | {'int': 8599} |
| `chromeRenderers` | {'int': 8599} |
| `chromeTabs` | {'int': 8599} |
| `chromeTabsProbedProfiles` | {'int': 8599} |
| `chromeUtilityPssKb` | {'int': 8599} |
| `desktopPssKb` | {'int': 8599} |
| `hostPssKb` | {'int': 8599} |
| `kind` | {'str': 8599} |
| `memAvailableKb` | {'int': 8599} |
| `memTotalKb` | {'int': 8599} |
| `otherPssKb` | {'int': 8599} |
| `processes` | {'int': 8599} |
| `pssFallbackProcesses` | {'int': 8599} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
