# sandbox_telemetry_parse — 2026-12-10 05:50:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3571672 lines=7908
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7892 |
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
| `chromeBrowserPssKb` | {'int': 7892} |
| `chromeGpuPssKb` | {'int': 7892} |
| `chromeOtherPssKb` | {'int': 7892} |
| `chromeProcesses` | {'int': 7892} |
| `chromeProfiles` | {'int': 7892} |
| `chromeRendererMaxPssKb` | {'int': 7892} |
| `chromeRendererPssKb` | {'int': 7892} |
| `chromeRenderers` | {'int': 7892} |
| `chromeTabs` | {'int': 7892} |
| `chromeTabsProbedProfiles` | {'int': 7892} |
| `chromeUtilityPssKb` | {'int': 7892} |
| `desktopPssKb` | {'int': 7892} |
| `hostPssKb` | {'int': 7892} |
| `kind` | {'str': 7892} |
| `memAvailableKb` | {'int': 7892} |
| `memTotalKb` | {'int': 7892} |
| `otherPssKb` | {'int': 7892} |
| `processes` | {'int': 7892} |
| `pssFallbackProcesses` | {'int': 7892} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
