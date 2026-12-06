# sandbox_telemetry_parse — 2026-12-06 12:45:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1772885 lines=3930
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3918 |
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
| `chromeBrowserPssKb` | {'int': 3918} |
| `chromeGpuPssKb` | {'int': 3918} |
| `chromeOtherPssKb` | {'int': 3918} |
| `chromeProcesses` | {'int': 3918} |
| `chromeProfiles` | {'int': 3918} |
| `chromeRendererMaxPssKb` | {'int': 3918} |
| `chromeRendererPssKb` | {'int': 3918} |
| `chromeRenderers` | {'int': 3918} |
| `chromeTabs` | {'int': 3918} |
| `chromeTabsProbedProfiles` | {'int': 3918} |
| `chromeUtilityPssKb` | {'int': 3918} |
| `desktopPssKb` | {'int': 3918} |
| `hostPssKb` | {'int': 3918} |
| `kind` | {'str': 3918} |
| `memAvailableKb` | {'int': 3918} |
| `memTotalKb` | {'int': 3918} |
| `otherPssKb` | {'int': 3918} |
| `processes` | {'int': 3918} |
| `pssFallbackProcesses` | {'int': 3918} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
