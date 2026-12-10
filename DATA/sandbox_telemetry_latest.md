# sandbox_telemetry_parse — 2026-12-10 20:43:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3876610 lines=8583
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8565 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8565} |
| `chromeGpuPssKb` | {'int': 8565} |
| `chromeOtherPssKb` | {'int': 8565} |
| `chromeProcesses` | {'int': 8565} |
| `chromeProfiles` | {'int': 8565} |
| `chromeRendererMaxPssKb` | {'int': 8565} |
| `chromeRendererPssKb` | {'int': 8565} |
| `chromeRenderers` | {'int': 8565} |
| `chromeTabs` | {'int': 8565} |
| `chromeTabsProbedProfiles` | {'int': 8565} |
| `chromeUtilityPssKb` | {'int': 8565} |
| `desktopPssKb` | {'int': 8565} |
| `hostPssKb` | {'int': 8565} |
| `kind` | {'str': 8565} |
| `memAvailableKb` | {'int': 8565} |
| `memTotalKb` | {'int': 8565} |
| `otherPssKb` | {'int': 8565} |
| `processes` | {'int': 8565} |
| `pssFallbackProcesses` | {'int': 8565} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
