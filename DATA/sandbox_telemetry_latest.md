# sandbox_telemetry_parse — 2026-12-08 14:27:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2790051 lines=6177
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6165 |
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
| `chromeBrowserPssKb` | {'int': 6165} |
| `chromeGpuPssKb` | {'int': 6165} |
| `chromeOtherPssKb` | {'int': 6165} |
| `chromeProcesses` | {'int': 6165} |
| `chromeProfiles` | {'int': 6165} |
| `chromeRendererMaxPssKb` | {'int': 6165} |
| `chromeRendererPssKb` | {'int': 6165} |
| `chromeRenderers` | {'int': 6165} |
| `chromeTabs` | {'int': 6165} |
| `chromeTabsProbedProfiles` | {'int': 6165} |
| `chromeUtilityPssKb` | {'int': 6165} |
| `desktopPssKb` | {'int': 6165} |
| `hostPssKb` | {'int': 6165} |
| `kind` | {'str': 6165} |
| `memAvailableKb` | {'int': 6165} |
| `memTotalKb` | {'int': 6165} |
| `otherPssKb` | {'int': 6165} |
| `processes` | {'int': 6165} |
| `pssFallbackProcesses` | {'int': 6165} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
