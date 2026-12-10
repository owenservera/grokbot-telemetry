# sandbox_telemetry_parse — 2026-12-10 14:14:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3741954 lines=8284
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8268 |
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
| `chromeBrowserPssKb` | {'int': 8268} |
| `chromeGpuPssKb` | {'int': 8268} |
| `chromeOtherPssKb` | {'int': 8268} |
| `chromeProcesses` | {'int': 8268} |
| `chromeProfiles` | {'int': 8268} |
| `chromeRendererMaxPssKb` | {'int': 8268} |
| `chromeRendererPssKb` | {'int': 8268} |
| `chromeRenderers` | {'int': 8268} |
| `chromeTabs` | {'int': 8268} |
| `chromeTabsProbedProfiles` | {'int': 8268} |
| `chromeUtilityPssKb` | {'int': 8268} |
| `desktopPssKb` | {'int': 8268} |
| `hostPssKb` | {'int': 8268} |
| `kind` | {'str': 8268} |
| `memAvailableKb` | {'int': 8268} |
| `memTotalKb` | {'int': 8268} |
| `otherPssKb` | {'int': 8268} |
| `processes` | {'int': 8268} |
| `pssFallbackProcesses` | {'int': 8268} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
