# sandbox_telemetry_parse — 2026-12-07 10:01:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2196120 lines=4865
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4853 |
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
| `chromeBrowserPssKb` | {'int': 4853} |
| `chromeGpuPssKb` | {'int': 4853} |
| `chromeOtherPssKb` | {'int': 4853} |
| `chromeProcesses` | {'int': 4853} |
| `chromeProfiles` | {'int': 4853} |
| `chromeRendererMaxPssKb` | {'int': 4853} |
| `chromeRendererPssKb` | {'int': 4853} |
| `chromeRenderers` | {'int': 4853} |
| `chromeTabs` | {'int': 4853} |
| `chromeTabsProbedProfiles` | {'int': 4853} |
| `chromeUtilityPssKb` | {'int': 4853} |
| `desktopPssKb` | {'int': 4853} |
| `hostPssKb` | {'int': 4853} |
| `kind` | {'str': 4853} |
| `memAvailableKb` | {'int': 4853} |
| `memTotalKb` | {'int': 4853} |
| `otherPssKb` | {'int': 4853} |
| `processes` | {'int': 4853} |
| `pssFallbackProcesses` | {'int': 4853} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
