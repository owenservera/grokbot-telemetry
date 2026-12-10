# sandbox_telemetry_parse — 2026-12-11 00:02:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3942738 lines=8729
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8711 |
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
| `chromeBrowserPssKb` | {'int': 8711} |
| `chromeGpuPssKb` | {'int': 8711} |
| `chromeOtherPssKb` | {'int': 8711} |
| `chromeProcesses` | {'int': 8711} |
| `chromeProfiles` | {'int': 8711} |
| `chromeRendererMaxPssKb` | {'int': 8711} |
| `chromeRendererPssKb` | {'int': 8711} |
| `chromeRenderers` | {'int': 8711} |
| `chromeTabs` | {'int': 8711} |
| `chromeTabsProbedProfiles` | {'int': 8711} |
| `chromeUtilityPssKb` | {'int': 8711} |
| `desktopPssKb` | {'int': 8711} |
| `hostPssKb` | {'int': 8711} |
| `kind` | {'str': 8711} |
| `memAvailableKb` | {'int': 8711} |
| `memTotalKb` | {'int': 8711} |
| `otherPssKb` | {'int': 8711} |
| `processes` | {'int': 8711} |
| `pssFallbackProcesses` | {'int': 8711} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
