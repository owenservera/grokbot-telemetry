# sandbox_telemetry_parse — 2026-12-10 15:58:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3775923 lines=8359
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8343 |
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
| `chromeBrowserPssKb` | {'int': 8343} |
| `chromeGpuPssKb` | {'int': 8343} |
| `chromeOtherPssKb` | {'int': 8343} |
| `chromeProcesses` | {'int': 8343} |
| `chromeProfiles` | {'int': 8343} |
| `chromeRendererMaxPssKb` | {'int': 8343} |
| `chromeRendererPssKb` | {'int': 8343} |
| `chromeRenderers` | {'int': 8343} |
| `chromeTabs` | {'int': 8343} |
| `chromeTabsProbedProfiles` | {'int': 8343} |
| `chromeUtilityPssKb` | {'int': 8343} |
| `desktopPssKb` | {'int': 8343} |
| `hostPssKb` | {'int': 8343} |
| `kind` | {'str': 8343} |
| `memAvailableKb` | {'int': 8343} |
| `memTotalKb` | {'int': 8343} |
| `otherPssKb` | {'int': 8343} |
| `processes` | {'int': 8343} |
| `pssFallbackProcesses` | {'int': 8343} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
