# sandbox_telemetry_parse — 2026-11-29 12:05:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1380639 lines=3058
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3050 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 3050} |
| `chromeGpuPssKb` | {'int': 3050} |
| `chromeOtherPssKb` | {'int': 3050} |
| `chromeProcesses` | {'int': 3050} |
| `chromeProfiles` | {'int': 3050} |
| `chromeRendererMaxPssKb` | {'int': 3050} |
| `chromeRendererPssKb` | {'int': 3050} |
| `chromeRenderers` | {'int': 3050} |
| `chromeTabs` | {'int': 3050} |
| `chromeTabsProbedProfiles` | {'int': 3050} |
| `chromeUtilityPssKb` | {'int': 3050} |
| `desktopPssKb` | {'int': 3050} |
| `hostPssKb` | {'int': 3050} |
| `kind` | {'str': 3050} |
| `memAvailableKb` | {'int': 3050} |
| `memTotalKb` | {'int': 3050} |
| `otherPssKb` | {'int': 3050} |
| `processes` | {'int': 3050} |
| `pssFallbackProcesses` | {'int': 3050} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
