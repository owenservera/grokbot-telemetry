# sandbox_telemetry_parse — 2026-12-10 17:27:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3807772 lines=8431
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8413 |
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
| `chromeBrowserPssKb` | {'int': 8413} |
| `chromeGpuPssKb` | {'int': 8413} |
| `chromeOtherPssKb` | {'int': 8413} |
| `chromeProcesses` | {'int': 8413} |
| `chromeProfiles` | {'int': 8413} |
| `chromeRendererMaxPssKb` | {'int': 8413} |
| `chromeRendererPssKb` | {'int': 8413} |
| `chromeRenderers` | {'int': 8413} |
| `chromeTabs` | {'int': 8413} |
| `chromeTabsProbedProfiles` | {'int': 8413} |
| `chromeUtilityPssKb` | {'int': 8413} |
| `desktopPssKb` | {'int': 8413} |
| `hostPssKb` | {'int': 8413} |
| `kind` | {'str': 8413} |
| `memAvailableKb` | {'int': 8413} |
| `memTotalKb` | {'int': 8413} |
| `otherPssKb` | {'int': 8413} |
| `processes` | {'int': 8413} |
| `pssFallbackProcesses` | {'int': 8413} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
