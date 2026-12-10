# sandbox_telemetry_parse — 2026-12-10 10:29:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3665862 lines=8116
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8100 |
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
| `chromeBrowserPssKb` | {'int': 8100} |
| `chromeGpuPssKb` | {'int': 8100} |
| `chromeOtherPssKb` | {'int': 8100} |
| `chromeProcesses` | {'int': 8100} |
| `chromeProfiles` | {'int': 8100} |
| `chromeRendererMaxPssKb` | {'int': 8100} |
| `chromeRendererPssKb` | {'int': 8100} |
| `chromeRenderers` | {'int': 8100} |
| `chromeTabs` | {'int': 8100} |
| `chromeTabsProbedProfiles` | {'int': 8100} |
| `chromeUtilityPssKb` | {'int': 8100} |
| `desktopPssKb` | {'int': 8100} |
| `hostPssKb` | {'int': 8100} |
| `kind` | {'str': 8100} |
| `memAvailableKb` | {'int': 8100} |
| `memTotalKb` | {'int': 8100} |
| `otherPssKb` | {'int': 8100} |
| `processes` | {'int': 8100} |
| `pssFallbackProcesses` | {'int': 8100} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
