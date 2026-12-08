# sandbox_telemetry_parse — 2026-12-08 13:20:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2769254 lines=6131
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6119 |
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
| `chromeBrowserPssKb` | {'int': 6119} |
| `chromeGpuPssKb` | {'int': 6119} |
| `chromeOtherPssKb` | {'int': 6119} |
| `chromeProcesses` | {'int': 6119} |
| `chromeProfiles` | {'int': 6119} |
| `chromeRendererMaxPssKb` | {'int': 6119} |
| `chromeRendererPssKb` | {'int': 6119} |
| `chromeRenderers` | {'int': 6119} |
| `chromeTabs` | {'int': 6119} |
| `chromeTabsProbedProfiles` | {'int': 6119} |
| `chromeUtilityPssKb` | {'int': 6119} |
| `desktopPssKb` | {'int': 6119} |
| `hostPssKb` | {'int': 6119} |
| `kind` | {'str': 6119} |
| `memAvailableKb` | {'int': 6119} |
| `memTotalKb` | {'int': 6119} |
| `otherPssKb` | {'int': 6119} |
| `processes` | {'int': 6119} |
| `pssFallbackProcesses` | {'int': 6119} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
