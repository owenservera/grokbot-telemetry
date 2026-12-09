# sandbox_telemetry_parse — 2026-12-09 18:28:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3342285 lines=7401
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7385 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7385} |
| `chromeGpuPssKb` | {'int': 7385} |
| `chromeOtherPssKb` | {'int': 7385} |
| `chromeProcesses` | {'int': 7385} |
| `chromeProfiles` | {'int': 7385} |
| `chromeRendererMaxPssKb` | {'int': 7385} |
| `chromeRendererPssKb` | {'int': 7385} |
| `chromeRenderers` | {'int': 7385} |
| `chromeTabs` | {'int': 7385} |
| `chromeTabsProbedProfiles` | {'int': 7385} |
| `chromeUtilityPssKb` | {'int': 7385} |
| `desktopPssKb` | {'int': 7385} |
| `hostPssKb` | {'int': 7385} |
| `kind` | {'str': 7385} |
| `memAvailableKb` | {'int': 7385} |
| `memTotalKb` | {'int': 7385} |
| `otherPssKb` | {'int': 7385} |
| `processes` | {'int': 7385} |
| `pssFallbackProcesses` | {'int': 7385} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
