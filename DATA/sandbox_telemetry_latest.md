# sandbox_telemetry_parse — 2026-11-30 12:13:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1846260 lines=4087
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4079 |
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
| `chromeBrowserPssKb` | {'int': 4079} |
| `chromeGpuPssKb` | {'int': 4079} |
| `chromeOtherPssKb` | {'int': 4079} |
| `chromeProcesses` | {'int': 4079} |
| `chromeProfiles` | {'int': 4079} |
| `chromeRendererMaxPssKb` | {'int': 4079} |
| `chromeRendererPssKb` | {'int': 4079} |
| `chromeRenderers` | {'int': 4079} |
| `chromeTabs` | {'int': 4079} |
| `chromeTabsProbedProfiles` | {'int': 4079} |
| `chromeUtilityPssKb` | {'int': 4079} |
| `desktopPssKb` | {'int': 4079} |
| `hostPssKb` | {'int': 4079} |
| `kind` | {'str': 4079} |
| `memAvailableKb` | {'int': 4079} |
| `memTotalKb` | {'int': 4079} |
| `otherPssKb` | {'int': 4079} |
| `processes` | {'int': 4079} |
| `pssFallbackProcesses` | {'int': 4079} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
