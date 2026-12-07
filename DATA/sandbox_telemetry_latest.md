# sandbox_telemetry_parse — 2026-12-07 19:45:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2400821 lines=5317
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5305 |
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
| `chromeBrowserPssKb` | {'int': 5305} |
| `chromeGpuPssKb` | {'int': 5305} |
| `chromeOtherPssKb` | {'int': 5305} |
| `chromeProcesses` | {'int': 5305} |
| `chromeProfiles` | {'int': 5305} |
| `chromeRendererMaxPssKb` | {'int': 5305} |
| `chromeRendererPssKb` | {'int': 5305} |
| `chromeRenderers` | {'int': 5305} |
| `chromeTabs` | {'int': 5305} |
| `chromeTabsProbedProfiles` | {'int': 5305} |
| `chromeUtilityPssKb` | {'int': 5305} |
| `desktopPssKb` | {'int': 5305} |
| `hostPssKb` | {'int': 5305} |
| `kind` | {'str': 5305} |
| `memAvailableKb` | {'int': 5305} |
| `memTotalKb` | {'int': 5305} |
| `otherPssKb` | {'int': 5305} |
| `processes` | {'int': 5305} |
| `pssFallbackProcesses` | {'int': 5305} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
