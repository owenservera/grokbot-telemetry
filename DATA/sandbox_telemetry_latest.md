# sandbox_telemetry_parse — 2026-12-06 00:03:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1532257 lines=3398
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3386 |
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
| `chromeBrowserPssKb` | {'int': 3386} |
| `chromeGpuPssKb` | {'int': 3386} |
| `chromeOtherPssKb` | {'int': 3386} |
| `chromeProcesses` | {'int': 3386} |
| `chromeProfiles` | {'int': 3386} |
| `chromeRendererMaxPssKb` | {'int': 3386} |
| `chromeRendererPssKb` | {'int': 3386} |
| `chromeRenderers` | {'int': 3386} |
| `chromeTabs` | {'int': 3386} |
| `chromeTabsProbedProfiles` | {'int': 3386} |
| `chromeUtilityPssKb` | {'int': 3386} |
| `desktopPssKb` | {'int': 3386} |
| `hostPssKb` | {'int': 3386} |
| `kind` | {'str': 3386} |
| `memAvailableKb` | {'int': 3386} |
| `memTotalKb` | {'int': 3386} |
| `otherPssKb` | {'int': 3386} |
| `processes` | {'int': 3386} |
| `pssFallbackProcesses` | {'int': 3386} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
