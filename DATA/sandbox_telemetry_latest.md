# sandbox_telemetry_parse — 2026-12-10 14:49:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3754183 lines=8311
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8295 |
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
| `chromeBrowserPssKb` | {'int': 8295} |
| `chromeGpuPssKb` | {'int': 8295} |
| `chromeOtherPssKb` | {'int': 8295} |
| `chromeProcesses` | {'int': 8295} |
| `chromeProfiles` | {'int': 8295} |
| `chromeRendererMaxPssKb` | {'int': 8295} |
| `chromeRendererPssKb` | {'int': 8295} |
| `chromeRenderers` | {'int': 8295} |
| `chromeTabs` | {'int': 8295} |
| `chromeTabsProbedProfiles` | {'int': 8295} |
| `chromeUtilityPssKb` | {'int': 8295} |
| `desktopPssKb` | {'int': 8295} |
| `hostPssKb` | {'int': 8295} |
| `kind` | {'str': 8295} |
| `memAvailableKb` | {'int': 8295} |
| `memTotalKb` | {'int': 8295} |
| `otherPssKb` | {'int': 8295} |
| `processes` | {'int': 8295} |
| `pssFallbackProcesses` | {'int': 8295} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
