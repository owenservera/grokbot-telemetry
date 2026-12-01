# sandbox_telemetry_parse — 2026-12-01 10:10:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2266916 lines=5017
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5009 |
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
| `chromeBrowserPssKb` | {'int': 5009} |
| `chromeGpuPssKb` | {'int': 5009} |
| `chromeOtherPssKb` | {'int': 5009} |
| `chromeProcesses` | {'int': 5009} |
| `chromeProfiles` | {'int': 5009} |
| `chromeRendererMaxPssKb` | {'int': 5009} |
| `chromeRendererPssKb` | {'int': 5009} |
| `chromeRenderers` | {'int': 5009} |
| `chromeTabs` | {'int': 5009} |
| `chromeTabsProbedProfiles` | {'int': 5009} |
| `chromeUtilityPssKb` | {'int': 5009} |
| `desktopPssKb` | {'int': 5009} |
| `hostPssKb` | {'int': 5009} |
| `kind` | {'str': 5009} |
| `memAvailableKb` | {'int': 5009} |
| `memTotalKb` | {'int': 5009} |
| `otherPssKb` | {'int': 5009} |
| `processes` | {'int': 5009} |
| `pssFallbackProcesses` | {'int': 5009} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
