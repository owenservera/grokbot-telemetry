# sandbox_telemetry_parse — 2026-12-08 16:24:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2833500 lines=6273
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6261 |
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
| `chromeBrowserPssKb` | {'int': 6261} |
| `chromeGpuPssKb` | {'int': 6261} |
| `chromeOtherPssKb` | {'int': 6261} |
| `chromeProcesses` | {'int': 6261} |
| `chromeProfiles` | {'int': 6261} |
| `chromeRendererMaxPssKb` | {'int': 6261} |
| `chromeRendererPssKb` | {'int': 6261} |
| `chromeRenderers` | {'int': 6261} |
| `chromeTabs` | {'int': 6261} |
| `chromeTabsProbedProfiles` | {'int': 6261} |
| `chromeUtilityPssKb` | {'int': 6261} |
| `desktopPssKb` | {'int': 6261} |
| `hostPssKb` | {'int': 6261} |
| `kind` | {'str': 6261} |
| `memAvailableKb` | {'int': 6261} |
| `memTotalKb` | {'int': 6261} |
| `otherPssKb` | {'int': 6261} |
| `processes` | {'int': 6261} |
| `pssFallbackProcesses` | {'int': 6261} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
