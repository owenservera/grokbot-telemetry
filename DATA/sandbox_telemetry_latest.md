# sandbox_telemetry_parse — 2026-12-08 13:40:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2776487 lines=6147
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6135 |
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
| `chromeBrowserPssKb` | {'int': 6135} |
| `chromeGpuPssKb` | {'int': 6135} |
| `chromeOtherPssKb` | {'int': 6135} |
| `chromeProcesses` | {'int': 6135} |
| `chromeProfiles` | {'int': 6135} |
| `chromeRendererMaxPssKb` | {'int': 6135} |
| `chromeRendererPssKb` | {'int': 6135} |
| `chromeRenderers` | {'int': 6135} |
| `chromeTabs` | {'int': 6135} |
| `chromeTabsProbedProfiles` | {'int': 6135} |
| `chromeUtilityPssKb` | {'int': 6135} |
| `desktopPssKb` | {'int': 6135} |
| `hostPssKb` | {'int': 6135} |
| `kind` | {'str': 6135} |
| `memAvailableKb` | {'int': 6135} |
| `memTotalKb` | {'int': 6135} |
| `otherPssKb` | {'int': 6135} |
| `processes` | {'int': 6135} |
| `pssFallbackProcesses` | {'int': 6135} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
