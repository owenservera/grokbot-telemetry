# sandbox_telemetry_parse — 2026-12-06 09:57:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1717681 lines=3808
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3796 |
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
| `chromeBrowserPssKb` | {'int': 3796} |
| `chromeGpuPssKb` | {'int': 3796} |
| `chromeOtherPssKb` | {'int': 3796} |
| `chromeProcesses` | {'int': 3796} |
| `chromeProfiles` | {'int': 3796} |
| `chromeRendererMaxPssKb` | {'int': 3796} |
| `chromeRendererPssKb` | {'int': 3796} |
| `chromeRenderers` | {'int': 3796} |
| `chromeTabs` | {'int': 3796} |
| `chromeTabsProbedProfiles` | {'int': 3796} |
| `chromeUtilityPssKb` | {'int': 3796} |
| `desktopPssKb` | {'int': 3796} |
| `hostPssKb` | {'int': 3796} |
| `kind` | {'str': 3796} |
| `memAvailableKb` | {'int': 3796} |
| `memTotalKb` | {'int': 3796} |
| `otherPssKb` | {'int': 3796} |
| `processes` | {'int': 3796} |
| `pssFallbackProcesses` | {'int': 3796} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
