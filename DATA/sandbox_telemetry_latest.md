# sandbox_telemetry_parse — 2026-11-29 12:53:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1396932 lines=3094
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3086 |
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
| `chromeBrowserPssKb` | {'int': 3086} |
| `chromeGpuPssKb` | {'int': 3086} |
| `chromeOtherPssKb` | {'int': 3086} |
| `chromeProcesses` | {'int': 3086} |
| `chromeProfiles` | {'int': 3086} |
| `chromeRendererMaxPssKb` | {'int': 3086} |
| `chromeRendererPssKb` | {'int': 3086} |
| `chromeRenderers` | {'int': 3086} |
| `chromeTabs` | {'int': 3086} |
| `chromeTabsProbedProfiles` | {'int': 3086} |
| `chromeUtilityPssKb` | {'int': 3086} |
| `desktopPssKb` | {'int': 3086} |
| `hostPssKb` | {'int': 3086} |
| `kind` | {'str': 3086} |
| `memAvailableKb` | {'int': 3086} |
| `memTotalKb` | {'int': 3086} |
| `otherPssKb` | {'int': 3086} |
| `processes` | {'int': 3086} |
| `pssFallbackProcesses` | {'int': 3086} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
