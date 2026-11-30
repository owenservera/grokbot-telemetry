# sandbox_telemetry_parse — 2026-11-30 21:53:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2042178 lines=4520
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4512 |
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
| `chromeBrowserPssKb` | {'int': 4512} |
| `chromeGpuPssKb` | {'int': 4512} |
| `chromeOtherPssKb` | {'int': 4512} |
| `chromeProcesses` | {'int': 4512} |
| `chromeProfiles` | {'int': 4512} |
| `chromeRendererMaxPssKb` | {'int': 4512} |
| `chromeRendererPssKb` | {'int': 4512} |
| `chromeRenderers` | {'int': 4512} |
| `chromeTabs` | {'int': 4512} |
| `chromeTabsProbedProfiles` | {'int': 4512} |
| `chromeUtilityPssKb` | {'int': 4512} |
| `desktopPssKb` | {'int': 4512} |
| `hostPssKb` | {'int': 4512} |
| `kind` | {'str': 4512} |
| `memAvailableKb` | {'int': 4512} |
| `memTotalKb` | {'int': 4512} |
| `otherPssKb` | {'int': 4512} |
| `processes` | {'int': 4512} |
| `pssFallbackProcesses` | {'int': 4512} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
