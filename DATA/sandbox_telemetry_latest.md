# sandbox_telemetry_parse — 2026-12-09 05:47:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3089226 lines=6840
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6826 |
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
| `chromeBrowserPssKb` | {'int': 6826} |
| `chromeGpuPssKb` | {'int': 6826} |
| `chromeOtherPssKb` | {'int': 6826} |
| `chromeProcesses` | {'int': 6826} |
| `chromeProfiles` | {'int': 6826} |
| `chromeRendererMaxPssKb` | {'int': 6826} |
| `chromeRendererPssKb` | {'int': 6826} |
| `chromeRenderers` | {'int': 6826} |
| `chromeTabs` | {'int': 6826} |
| `chromeTabsProbedProfiles` | {'int': 6826} |
| `chromeUtilityPssKb` | {'int': 6826} |
| `desktopPssKb` | {'int': 6826} |
| `hostPssKb` | {'int': 6826} |
| `kind` | {'str': 6826} |
| `memAvailableKb` | {'int': 6826} |
| `memTotalKb` | {'int': 6826} |
| `otherPssKb` | {'int': 6826} |
| `processes` | {'int': 6826} |
| `pssFallbackProcesses` | {'int': 6826} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
