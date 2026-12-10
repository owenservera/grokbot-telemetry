# sandbox_telemetry_parse — 2026-12-10 12:29:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3707532 lines=8208
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8192 |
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
| `chromeBrowserPssKb` | {'int': 8192} |
| `chromeGpuPssKb` | {'int': 8192} |
| `chromeOtherPssKb` | {'int': 8192} |
| `chromeProcesses` | {'int': 8192} |
| `chromeProfiles` | {'int': 8192} |
| `chromeRendererMaxPssKb` | {'int': 8192} |
| `chromeRendererPssKb` | {'int': 8192} |
| `chromeRenderers` | {'int': 8192} |
| `chromeTabs` | {'int': 8192} |
| `chromeTabsProbedProfiles` | {'int': 8192} |
| `chromeUtilityPssKb` | {'int': 8192} |
| `desktopPssKb` | {'int': 8192} |
| `hostPssKb` | {'int': 8192} |
| `kind` | {'str': 8192} |
| `memAvailableKb` | {'int': 8192} |
| `memTotalKb` | {'int': 8192} |
| `otherPssKb` | {'int': 8192} |
| `processes` | {'int': 8192} |
| `pssFallbackProcesses` | {'int': 8192} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
