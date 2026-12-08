# sandbox_telemetry_parse — 2026-12-08 15:28:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2810406 lines=6222
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6210 |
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
| `chromeBrowserPssKb` | {'int': 6210} |
| `chromeGpuPssKb` | {'int': 6210} |
| `chromeOtherPssKb` | {'int': 6210} |
| `chromeProcesses` | {'int': 6210} |
| `chromeProfiles` | {'int': 6210} |
| `chromeRendererMaxPssKb` | {'int': 6210} |
| `chromeRendererPssKb` | {'int': 6210} |
| `chromeRenderers` | {'int': 6210} |
| `chromeTabs` | {'int': 6210} |
| `chromeTabsProbedProfiles` | {'int': 6210} |
| `chromeUtilityPssKb` | {'int': 6210} |
| `desktopPssKb` | {'int': 6210} |
| `hostPssKb` | {'int': 6210} |
| `kind` | {'str': 6210} |
| `memAvailableKb` | {'int': 6210} |
| `memTotalKb` | {'int': 6210} |
| `otherPssKb` | {'int': 6210} |
| `processes` | {'int': 6210} |
| `pssFallbackProcesses` | {'int': 6210} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
