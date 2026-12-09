# sandbox_telemetry_parse — 2026-12-09 19:20:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3357234 lines=7434
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7418 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7418} |
| `chromeGpuPssKb` | {'int': 7418} |
| `chromeOtherPssKb` | {'int': 7418} |
| `chromeProcesses` | {'int': 7418} |
| `chromeProfiles` | {'int': 7418} |
| `chromeRendererMaxPssKb` | {'int': 7418} |
| `chromeRendererPssKb` | {'int': 7418} |
| `chromeRenderers` | {'int': 7418} |
| `chromeTabs` | {'int': 7418} |
| `chromeTabsProbedProfiles` | {'int': 7418} |
| `chromeUtilityPssKb` | {'int': 7418} |
| `desktopPssKb` | {'int': 7418} |
| `hostPssKb` | {'int': 7418} |
| `kind` | {'str': 7418} |
| `memAvailableKb` | {'int': 7418} |
| `memTotalKb` | {'int': 7418} |
| `otherPssKb` | {'int': 7418} |
| `processes` | {'int': 7418} |
| `pssFallbackProcesses` | {'int': 7418} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
