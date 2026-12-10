# sandbox_telemetry_parse — 2026-12-10 19:39:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3852606 lines=8530
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8512 |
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
| `chromeBrowserPssKb` | {'int': 8512} |
| `chromeGpuPssKb` | {'int': 8512} |
| `chromeOtherPssKb` | {'int': 8512} |
| `chromeProcesses` | {'int': 8512} |
| `chromeProfiles` | {'int': 8512} |
| `chromeRendererMaxPssKb` | {'int': 8512} |
| `chromeRendererPssKb` | {'int': 8512} |
| `chromeRenderers` | {'int': 8512} |
| `chromeTabs` | {'int': 8512} |
| `chromeTabsProbedProfiles` | {'int': 8512} |
| `chromeUtilityPssKb` | {'int': 8512} |
| `desktopPssKb` | {'int': 8512} |
| `hostPssKb` | {'int': 8512} |
| `kind` | {'str': 8512} |
| `memAvailableKb` | {'int': 8512} |
| `memTotalKb` | {'int': 8512} |
| `otherPssKb` | {'int': 8512} |
| `processes` | {'int': 8512} |
| `pssFallbackProcesses` | {'int': 8512} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
