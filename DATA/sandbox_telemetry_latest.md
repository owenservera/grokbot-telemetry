# sandbox_telemetry_parse — 2026-12-08 15:21:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2808598 lines=6218
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6206 |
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
| `chromeBrowserPssKb` | {'int': 6206} |
| `chromeGpuPssKb` | {'int': 6206} |
| `chromeOtherPssKb` | {'int': 6206} |
| `chromeProcesses` | {'int': 6206} |
| `chromeProfiles` | {'int': 6206} |
| `chromeRendererMaxPssKb` | {'int': 6206} |
| `chromeRendererPssKb` | {'int': 6206} |
| `chromeRenderers` | {'int': 6206} |
| `chromeTabs` | {'int': 6206} |
| `chromeTabsProbedProfiles` | {'int': 6206} |
| `chromeUtilityPssKb` | {'int': 6206} |
| `desktopPssKb` | {'int': 6206} |
| `hostPssKb` | {'int': 6206} |
| `kind` | {'str': 6206} |
| `memAvailableKb` | {'int': 6206} |
| `memTotalKb` | {'int': 6206} |
| `otherPssKb` | {'int': 6206} |
| `processes` | {'int': 6206} |
| `pssFallbackProcesses` | {'int': 6206} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
