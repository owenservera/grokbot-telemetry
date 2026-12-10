# sandbox_telemetry_parse — 2026-12-10 06:15:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3580264 lines=7927
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7911 |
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
| `chromeBrowserPssKb` | {'int': 7911} |
| `chromeGpuPssKb` | {'int': 7911} |
| `chromeOtherPssKb` | {'int': 7911} |
| `chromeProcesses` | {'int': 7911} |
| `chromeProfiles` | {'int': 7911} |
| `chromeRendererMaxPssKb` | {'int': 7911} |
| `chromeRendererPssKb` | {'int': 7911} |
| `chromeRenderers` | {'int': 7911} |
| `chromeTabs` | {'int': 7911} |
| `chromeTabsProbedProfiles` | {'int': 7911} |
| `chromeUtilityPssKb` | {'int': 7911} |
| `desktopPssKb` | {'int': 7911} |
| `hostPssKb` | {'int': 7911} |
| `kind` | {'str': 7911} |
| `memAvailableKb` | {'int': 7911} |
| `memTotalKb` | {'int': 7911} |
| `otherPssKb` | {'int': 7911} |
| `processes` | {'int': 7911} |
| `pssFallbackProcesses` | {'int': 7911} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
