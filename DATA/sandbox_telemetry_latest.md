# sandbox_telemetry_parse — 2026-12-10 13:01:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3717496 lines=8230
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8214 |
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
| `chromeBrowserPssKb` | {'int': 8214} |
| `chromeGpuPssKb` | {'int': 8214} |
| `chromeOtherPssKb` | {'int': 8214} |
| `chromeProcesses` | {'int': 8214} |
| `chromeProfiles` | {'int': 8214} |
| `chromeRendererMaxPssKb` | {'int': 8214} |
| `chromeRendererPssKb` | {'int': 8214} |
| `chromeRenderers` | {'int': 8214} |
| `chromeTabs` | {'int': 8214} |
| `chromeTabsProbedProfiles` | {'int': 8214} |
| `chromeUtilityPssKb` | {'int': 8214} |
| `desktopPssKb` | {'int': 8214} |
| `hostPssKb` | {'int': 8214} |
| `kind` | {'str': 8214} |
| `memAvailableKb` | {'int': 8214} |
| `memTotalKb` | {'int': 8214} |
| `otherPssKb` | {'int': 8214} |
| `processes` | {'int': 8214} |
| `pssFallbackProcesses` | {'int': 8214} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
