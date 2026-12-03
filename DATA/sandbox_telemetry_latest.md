# sandbox_telemetry_parse — 2026-12-03 15:52:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=486550 lines=1084
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1074 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 1074} |
| `chromeGpuPssKb` | {'int': 1074} |
| `chromeOtherPssKb` | {'int': 1074} |
| `chromeProcesses` | {'int': 1074} |
| `chromeProfiles` | {'int': 1074} |
| `chromeRendererMaxPssKb` | {'int': 1074} |
| `chromeRendererPssKb` | {'int': 1074} |
| `chromeRenderers` | {'int': 1074} |
| `chromeTabs` | {'int': 1074} |
| `chromeTabsProbedProfiles` | {'int': 1074} |
| `chromeUtilityPssKb` | {'int': 1074} |
| `desktopPssKb` | {'int': 1074} |
| `hostPssKb` | {'int': 1074} |
| `kind` | {'str': 1074} |
| `memAvailableKb` | {'int': 1074} |
| `memTotalKb` | {'int': 1074} |
| `otherPssKb` | {'int': 1074} |
| `processes` | {'int': 1074} |
| `pssFallbackProcesses` | {'int': 1074} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
