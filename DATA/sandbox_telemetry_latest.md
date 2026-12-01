# sandbox_telemetry_parse — 2026-12-01 13:12:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2328860 lines=5154
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5146 |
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
| `chromeBrowserPssKb` | {'int': 5146} |
| `chromeGpuPssKb` | {'int': 5146} |
| `chromeOtherPssKb` | {'int': 5146} |
| `chromeProcesses` | {'int': 5146} |
| `chromeProfiles` | {'int': 5146} |
| `chromeRendererMaxPssKb` | {'int': 5146} |
| `chromeRendererPssKb` | {'int': 5146} |
| `chromeRenderers` | {'int': 5146} |
| `chromeTabs` | {'int': 5146} |
| `chromeTabsProbedProfiles` | {'int': 5146} |
| `chromeUtilityPssKb` | {'int': 5146} |
| `desktopPssKb` | {'int': 5146} |
| `hostPssKb` | {'int': 5146} |
| `kind` | {'str': 5146} |
| `memAvailableKb` | {'int': 5146} |
| `memTotalKb` | {'int': 5146} |
| `otherPssKb` | {'int': 5146} |
| `processes` | {'int': 5146} |
| `pssFallbackProcesses` | {'int': 5146} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
