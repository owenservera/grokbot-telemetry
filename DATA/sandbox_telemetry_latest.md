# sandbox_telemetry_parse — 2026-12-08 08:51:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2677419 lines=5928
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5916 |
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
| `chromeBrowserPssKb` | {'int': 5916} |
| `chromeGpuPssKb` | {'int': 5916} |
| `chromeOtherPssKb` | {'int': 5916} |
| `chromeProcesses` | {'int': 5916} |
| `chromeProfiles` | {'int': 5916} |
| `chromeRendererMaxPssKb` | {'int': 5916} |
| `chromeRendererPssKb` | {'int': 5916} |
| `chromeRenderers` | {'int': 5916} |
| `chromeTabs` | {'int': 5916} |
| `chromeTabsProbedProfiles` | {'int': 5916} |
| `chromeUtilityPssKb` | {'int': 5916} |
| `desktopPssKb` | {'int': 5916} |
| `hostPssKb` | {'int': 5916} |
| `kind` | {'str': 5916} |
| `memAvailableKb` | {'int': 5916} |
| `memTotalKb` | {'int': 5916} |
| `otherPssKb` | {'int': 5916} |
| `processes` | {'int': 5916} |
| `pssFallbackProcesses` | {'int': 5916} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
