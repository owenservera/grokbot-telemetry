# sandbox_telemetry_parse — 2026-11-29 07:49:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1286555 lines=2850
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2842 |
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
| `chromeBrowserPssKb` | {'int': 2842} |
| `chromeGpuPssKb` | {'int': 2842} |
| `chromeOtherPssKb` | {'int': 2842} |
| `chromeProcesses` | {'int': 2842} |
| `chromeProfiles` | {'int': 2842} |
| `chromeRendererMaxPssKb` | {'int': 2842} |
| `chromeRendererPssKb` | {'int': 2842} |
| `chromeRenderers` | {'int': 2842} |
| `chromeTabs` | {'int': 2842} |
| `chromeTabsProbedProfiles` | {'int': 2842} |
| `chromeUtilityPssKb` | {'int': 2842} |
| `desktopPssKb` | {'int': 2842} |
| `hostPssKb` | {'int': 2842} |
| `kind` | {'str': 2842} |
| `memAvailableKb` | {'int': 2842} |
| `memTotalKb` | {'int': 2842} |
| `otherPssKb` | {'int': 2842} |
| `processes` | {'int': 2842} |
| `pssFallbackProcesses` | {'int': 2842} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
