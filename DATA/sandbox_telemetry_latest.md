# sandbox_telemetry_parse — 2026-12-10 17:07:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3801884 lines=8418
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8400 |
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
| `chromeBrowserPssKb` | {'int': 8400} |
| `chromeGpuPssKb` | {'int': 8400} |
| `chromeOtherPssKb` | {'int': 8400} |
| `chromeProcesses` | {'int': 8400} |
| `chromeProfiles` | {'int': 8400} |
| `chromeRendererMaxPssKb` | {'int': 8400} |
| `chromeRendererPssKb` | {'int': 8400} |
| `chromeRenderers` | {'int': 8400} |
| `chromeTabs` | {'int': 8400} |
| `chromeTabsProbedProfiles` | {'int': 8400} |
| `chromeUtilityPssKb` | {'int': 8400} |
| `desktopPssKb` | {'int': 8400} |
| `hostPssKb` | {'int': 8400} |
| `kind` | {'str': 8400} |
| `memAvailableKb` | {'int': 8400} |
| `memTotalKb` | {'int': 8400} |
| `otherPssKb` | {'int': 8400} |
| `processes` | {'int': 8400} |
| `pssFallbackProcesses` | {'int': 8400} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
