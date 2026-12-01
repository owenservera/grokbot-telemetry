# sandbox_telemetry_parse — 2026-12-01 20:22:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2457918 lines=5441
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5431 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5431} |
| `chromeGpuPssKb` | {'int': 5431} |
| `chromeOtherPssKb` | {'int': 5431} |
| `chromeProcesses` | {'int': 5431} |
| `chromeProfiles` | {'int': 5431} |
| `chromeRendererMaxPssKb` | {'int': 5431} |
| `chromeRendererPssKb` | {'int': 5431} |
| `chromeRenderers` | {'int': 5431} |
| `chromeTabs` | {'int': 5431} |
| `chromeTabsProbedProfiles` | {'int': 5431} |
| `chromeUtilityPssKb` | {'int': 5431} |
| `desktopPssKb` | {'int': 5431} |
| `hostPssKb` | {'int': 5431} |
| `kind` | {'str': 5431} |
| `memAvailableKb` | {'int': 5431} |
| `memTotalKb` | {'int': 5431} |
| `otherPssKb` | {'int': 5431} |
| `processes` | {'int': 5431} |
| `pssFallbackProcesses` | {'int': 5431} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
