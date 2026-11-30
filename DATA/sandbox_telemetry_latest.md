# sandbox_telemetry_parse — 2026-11-30 14:05:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1887458 lines=4178
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4170 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 4170} |
| `chromeGpuPssKb` | {'int': 4170} |
| `chromeOtherPssKb` | {'int': 4170} |
| `chromeProcesses` | {'int': 4170} |
| `chromeProfiles` | {'int': 4170} |
| `chromeRendererMaxPssKb` | {'int': 4170} |
| `chromeRendererPssKb` | {'int': 4170} |
| `chromeRenderers` | {'int': 4170} |
| `chromeTabs` | {'int': 4170} |
| `chromeTabsProbedProfiles` | {'int': 4170} |
| `chromeUtilityPssKb` | {'int': 4170} |
| `desktopPssKb` | {'int': 4170} |
| `hostPssKb` | {'int': 4170} |
| `kind` | {'str': 4170} |
| `memAvailableKb` | {'int': 4170} |
| `memTotalKb` | {'int': 4170} |
| `otherPssKb` | {'int': 4170} |
| `processes` | {'int': 4170} |
| `pssFallbackProcesses` | {'int': 4170} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
