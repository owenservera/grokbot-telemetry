# sandbox_telemetry_parse — 2026-11-30 01:24:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1647234 lines=3647
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3639 |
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
| `chromeBrowserPssKb` | {'int': 3639} |
| `chromeGpuPssKb` | {'int': 3639} |
| `chromeOtherPssKb` | {'int': 3639} |
| `chromeProcesses` | {'int': 3639} |
| `chromeProfiles` | {'int': 3639} |
| `chromeRendererMaxPssKb` | {'int': 3639} |
| `chromeRendererPssKb` | {'int': 3639} |
| `chromeRenderers` | {'int': 3639} |
| `chromeTabs` | {'int': 3639} |
| `chromeTabsProbedProfiles` | {'int': 3639} |
| `chromeUtilityPssKb` | {'int': 3639} |
| `desktopPssKb` | {'int': 3639} |
| `hostPssKb` | {'int': 3639} |
| `kind` | {'str': 3639} |
| `memAvailableKb` | {'int': 3639} |
| `memTotalKb` | {'int': 3639} |
| `otherPssKb` | {'int': 3639} |
| `processes` | {'int': 3639} |
| `pssFallbackProcesses` | {'int': 3639} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
