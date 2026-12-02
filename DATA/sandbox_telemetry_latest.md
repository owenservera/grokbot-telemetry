# sandbox_telemetry_parse — 2026-12-02 12:06:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2760430 lines=6110
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6100 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 6100} |
| `chromeGpuPssKb` | {'int': 6100} |
| `chromeOtherPssKb` | {'int': 6100} |
| `chromeProcesses` | {'int': 6100} |
| `chromeProfiles` | {'int': 6100} |
| `chromeRendererMaxPssKb` | {'int': 6100} |
| `chromeRendererPssKb` | {'int': 6100} |
| `chromeRenderers` | {'int': 6100} |
| `chromeTabs` | {'int': 6100} |
| `chromeTabsProbedProfiles` | {'int': 6100} |
| `chromeUtilityPssKb` | {'int': 6100} |
| `desktopPssKb` | {'int': 6100} |
| `hostPssKb` | {'int': 6100} |
| `kind` | {'str': 6100} |
| `memAvailableKb` | {'int': 6100} |
| `memTotalKb` | {'int': 6100} |
| `otherPssKb` | {'int': 6100} |
| `processes` | {'int': 6100} |
| `pssFallbackProcesses` | {'int': 6100} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
