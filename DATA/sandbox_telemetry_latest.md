# sandbox_telemetry_parse — 2026-12-08 22:18:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2939991 lines=6510
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6496 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6496} |
| `chromeGpuPssKb` | {'int': 6496} |
| `chromeOtherPssKb` | {'int': 6496} |
| `chromeProcesses` | {'int': 6496} |
| `chromeProfiles` | {'int': 6496} |
| `chromeRendererMaxPssKb` | {'int': 6496} |
| `chromeRendererPssKb` | {'int': 6496} |
| `chromeRenderers` | {'int': 6496} |
| `chromeTabs` | {'int': 6496} |
| `chromeTabsProbedProfiles` | {'int': 6496} |
| `chromeUtilityPssKb` | {'int': 6496} |
| `desktopPssKb` | {'int': 6496} |
| `hostPssKb` | {'int': 6496} |
| `kind` | {'str': 6496} |
| `memAvailableKb` | {'int': 6496} |
| `memTotalKb` | {'int': 6496} |
| `otherPssKb` | {'int': 6496} |
| `processes` | {'int': 6496} |
| `pssFallbackProcesses` | {'int': 6496} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
