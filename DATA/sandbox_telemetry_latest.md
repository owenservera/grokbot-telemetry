# sandbox_telemetry_parse — 2026-12-05 13:11:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1330548 lines=2952
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2940 |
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
| `chromeBrowserPssKb` | {'int': 2940} |
| `chromeGpuPssKb` | {'int': 2940} |
| `chromeOtherPssKb` | {'int': 2940} |
| `chromeProcesses` | {'int': 2940} |
| `chromeProfiles` | {'int': 2940} |
| `chromeRendererMaxPssKb` | {'int': 2940} |
| `chromeRendererPssKb` | {'int': 2940} |
| `chromeRenderers` | {'int': 2940} |
| `chromeTabs` | {'int': 2940} |
| `chromeTabsProbedProfiles` | {'int': 2940} |
| `chromeUtilityPssKb` | {'int': 2940} |
| `desktopPssKb` | {'int': 2940} |
| `hostPssKb` | {'int': 2940} |
| `kind` | {'str': 2940} |
| `memAvailableKb` | {'int': 2940} |
| `memTotalKb` | {'int': 2940} |
| `otherPssKb` | {'int': 2940} |
| `processes` | {'int': 2940} |
| `pssFallbackProcesses` | {'int': 2940} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
