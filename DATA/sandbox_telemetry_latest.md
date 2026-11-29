# sandbox_telemetry_parse — 2026-11-29 09:15:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1320033 lines=2924
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2916 |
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
| `chromeBrowserPssKb` | {'int': 2916} |
| `chromeGpuPssKb` | {'int': 2916} |
| `chromeOtherPssKb` | {'int': 2916} |
| `chromeProcesses` | {'int': 2916} |
| `chromeProfiles` | {'int': 2916} |
| `chromeRendererMaxPssKb` | {'int': 2916} |
| `chromeRendererPssKb` | {'int': 2916} |
| `chromeRenderers` | {'int': 2916} |
| `chromeTabs` | {'int': 2916} |
| `chromeTabsProbedProfiles` | {'int': 2916} |
| `chromeUtilityPssKb` | {'int': 2916} |
| `desktopPssKb` | {'int': 2916} |
| `hostPssKb` | {'int': 2916} |
| `kind` | {'str': 2916} |
| `memAvailableKb` | {'int': 2916} |
| `memTotalKb` | {'int': 2916} |
| `otherPssKb` | {'int': 2916} |
| `processes` | {'int': 2916} |
| `pssFallbackProcesses` | {'int': 2916} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
