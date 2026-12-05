# sandbox_telemetry_parse — 2026-12-05 20:34:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1465786 lines=3251
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3239 |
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
| `chromeBrowserPssKb` | {'int': 3239} |
| `chromeGpuPssKb` | {'int': 3239} |
| `chromeOtherPssKb` | {'int': 3239} |
| `chromeProcesses` | {'int': 3239} |
| `chromeProfiles` | {'int': 3239} |
| `chromeRendererMaxPssKb` | {'int': 3239} |
| `chromeRendererPssKb` | {'int': 3239} |
| `chromeRenderers` | {'int': 3239} |
| `chromeTabs` | {'int': 3239} |
| `chromeTabsProbedProfiles` | {'int': 3239} |
| `chromeUtilityPssKb` | {'int': 3239} |
| `desktopPssKb` | {'int': 3239} |
| `hostPssKb` | {'int': 3239} |
| `kind` | {'str': 3239} |
| `memAvailableKb` | {'int': 3239} |
| `memTotalKb` | {'int': 3239} |
| `otherPssKb` | {'int': 3239} |
| `processes` | {'int': 3239} |
| `pssFallbackProcesses` | {'int': 3239} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
