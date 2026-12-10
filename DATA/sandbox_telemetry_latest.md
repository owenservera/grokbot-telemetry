# sandbox_telemetry_parse — 2026-12-10 17:36:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3810489 lines=8437
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8419 |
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
| `chromeBrowserPssKb` | {'int': 8419} |
| `chromeGpuPssKb` | {'int': 8419} |
| `chromeOtherPssKb` | {'int': 8419} |
| `chromeProcesses` | {'int': 8419} |
| `chromeProfiles` | {'int': 8419} |
| `chromeRendererMaxPssKb` | {'int': 8419} |
| `chromeRendererPssKb` | {'int': 8419} |
| `chromeRenderers` | {'int': 8419} |
| `chromeTabs` | {'int': 8419} |
| `chromeTabsProbedProfiles` | {'int': 8419} |
| `chromeUtilityPssKb` | {'int': 8419} |
| `desktopPssKb` | {'int': 8419} |
| `hostPssKb` | {'int': 8419} |
| `kind` | {'str': 8419} |
| `memAvailableKb` | {'int': 8419} |
| `memTotalKb` | {'int': 8419} |
| `otherPssKb` | {'int': 8419} |
| `processes` | {'int': 8419} |
| `pssFallbackProcesses` | {'int': 8419} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
