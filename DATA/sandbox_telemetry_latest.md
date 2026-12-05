# sandbox_telemetry_parse — 2026-12-05 01:08:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1125734 lines=2499
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2487 |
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
| `chromeBrowserPssKb` | {'int': 2487} |
| `chromeGpuPssKb` | {'int': 2487} |
| `chromeOtherPssKb` | {'int': 2487} |
| `chromeProcesses` | {'int': 2487} |
| `chromeProfiles` | {'int': 2487} |
| `chromeRendererMaxPssKb` | {'int': 2487} |
| `chromeRendererPssKb` | {'int': 2487} |
| `chromeRenderers` | {'int': 2487} |
| `chromeTabs` | {'int': 2487} |
| `chromeTabsProbedProfiles` | {'int': 2487} |
| `chromeUtilityPssKb` | {'int': 2487} |
| `desktopPssKb` | {'int': 2487} |
| `hostPssKb` | {'int': 2487} |
| `kind` | {'str': 2487} |
| `memAvailableKb` | {'int': 2487} |
| `memTotalKb` | {'int': 2487} |
| `otherPssKb` | {'int': 2487} |
| `processes` | {'int': 2487} |
| `pssFallbackProcesses` | {'int': 2487} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
