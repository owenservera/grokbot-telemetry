# sandbox_telemetry_parse — 2026-11-30 03:16:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1677985 lines=3715
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3707 |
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
| `chromeBrowserPssKb` | {'int': 3707} |
| `chromeGpuPssKb` | {'int': 3707} |
| `chromeOtherPssKb` | {'int': 3707} |
| `chromeProcesses` | {'int': 3707} |
| `chromeProfiles` | {'int': 3707} |
| `chromeRendererMaxPssKb` | {'int': 3707} |
| `chromeRendererPssKb` | {'int': 3707} |
| `chromeRenderers` | {'int': 3707} |
| `chromeTabs` | {'int': 3707} |
| `chromeTabsProbedProfiles` | {'int': 3707} |
| `chromeUtilityPssKb` | {'int': 3707} |
| `desktopPssKb` | {'int': 3707} |
| `hostPssKb` | {'int': 3707} |
| `kind` | {'str': 3707} |
| `memAvailableKb` | {'int': 3707} |
| `memTotalKb` | {'int': 3707} |
| `otherPssKb` | {'int': 3707} |
| `processes` | {'int': 3707} |
| `pssFallbackProcesses` | {'int': 3707} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
