# sandbox_telemetry_parse — 2026-12-05 18:47:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1434577 lines=3182
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3170 |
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
| `chromeBrowserPssKb` | {'int': 3170} |
| `chromeGpuPssKb` | {'int': 3170} |
| `chromeOtherPssKb` | {'int': 3170} |
| `chromeProcesses` | {'int': 3170} |
| `chromeProfiles` | {'int': 3170} |
| `chromeRendererMaxPssKb` | {'int': 3170} |
| `chromeRendererPssKb` | {'int': 3170} |
| `chromeRenderers` | {'int': 3170} |
| `chromeTabs` | {'int': 3170} |
| `chromeTabsProbedProfiles` | {'int': 3170} |
| `chromeUtilityPssKb` | {'int': 3170} |
| `desktopPssKb` | {'int': 3170} |
| `hostPssKb` | {'int': 3170} |
| `kind` | {'str': 3170} |
| `memAvailableKb` | {'int': 3170} |
| `memTotalKb` | {'int': 3170} |
| `otherPssKb` | {'int': 3170} |
| `processes` | {'int': 3170} |
| `pssFallbackProcesses` | {'int': 3170} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
