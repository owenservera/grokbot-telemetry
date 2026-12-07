# sandbox_telemetry_parse — 2026-12-08 00:06:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2485050 lines=5503
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5491 |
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
| `chromeBrowserPssKb` | {'int': 5491} |
| `chromeGpuPssKb` | {'int': 5491} |
| `chromeOtherPssKb` | {'int': 5491} |
| `chromeProcesses` | {'int': 5491} |
| `chromeProfiles` | {'int': 5491} |
| `chromeRendererMaxPssKb` | {'int': 5491} |
| `chromeRendererPssKb` | {'int': 5491} |
| `chromeRenderers` | {'int': 5491} |
| `chromeTabs` | {'int': 5491} |
| `chromeTabsProbedProfiles` | {'int': 5491} |
| `chromeUtilityPssKb` | {'int': 5491} |
| `desktopPssKb` | {'int': 5491} |
| `hostPssKb` | {'int': 5491} |
| `kind` | {'str': 5491} |
| `memAvailableKb` | {'int': 5491} |
| `memTotalKb` | {'int': 5491} |
| `otherPssKb` | {'int': 5491} |
| `processes` | {'int': 5491} |
| `pssFallbackProcesses` | {'int': 5491} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
