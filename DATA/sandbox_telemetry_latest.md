# sandbox_telemetry_parse — 2026-12-10 17:51:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3814563 lines=8446
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8428 |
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
| `chromeBrowserPssKb` | {'int': 8428} |
| `chromeGpuPssKb` | {'int': 8428} |
| `chromeOtherPssKb` | {'int': 8428} |
| `chromeProcesses` | {'int': 8428} |
| `chromeProfiles` | {'int': 8428} |
| `chromeRendererMaxPssKb` | {'int': 8428} |
| `chromeRendererPssKb` | {'int': 8428} |
| `chromeRenderers` | {'int': 8428} |
| `chromeTabs` | {'int': 8428} |
| `chromeTabsProbedProfiles` | {'int': 8428} |
| `chromeUtilityPssKb` | {'int': 8428} |
| `desktopPssKb` | {'int': 8428} |
| `hostPssKb` | {'int': 8428} |
| `kind` | {'str': 8428} |
| `memAvailableKb` | {'int': 8428} |
| `memTotalKb` | {'int': 8428} |
| `otherPssKb` | {'int': 8428} |
| `processes` | {'int': 8428} |
| `pssFallbackProcesses` | {'int': 8428} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
