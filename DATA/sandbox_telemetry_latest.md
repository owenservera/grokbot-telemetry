# sandbox_telemetry_parse — 2026-12-10 22:42:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3916014 lines=8670
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8652 |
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
| `chromeBrowserPssKb` | {'int': 8652} |
| `chromeGpuPssKb` | {'int': 8652} |
| `chromeOtherPssKb` | {'int': 8652} |
| `chromeProcesses` | {'int': 8652} |
| `chromeProfiles` | {'int': 8652} |
| `chromeRendererMaxPssKb` | {'int': 8652} |
| `chromeRendererPssKb` | {'int': 8652} |
| `chromeRenderers` | {'int': 8652} |
| `chromeTabs` | {'int': 8652} |
| `chromeTabsProbedProfiles` | {'int': 8652} |
| `chromeUtilityPssKb` | {'int': 8652} |
| `desktopPssKb` | {'int': 8652} |
| `hostPssKb` | {'int': 8652} |
| `kind` | {'str': 8652} |
| `memAvailableKb` | {'int': 8652} |
| `memTotalKb` | {'int': 8652} |
| `otherPssKb` | {'int': 8652} |
| `processes` | {'int': 8652} |
| `pssFallbackProcesses` | {'int': 8652} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
