# sandbox_telemetry_parse — 2026-12-07 01:22:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2024037 lines=4485
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4473 |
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
| `chromeBrowserPssKb` | {'int': 4473} |
| `chromeGpuPssKb` | {'int': 4473} |
| `chromeOtherPssKb` | {'int': 4473} |
| `chromeProcesses` | {'int': 4473} |
| `chromeProfiles` | {'int': 4473} |
| `chromeRendererMaxPssKb` | {'int': 4473} |
| `chromeRendererPssKb` | {'int': 4473} |
| `chromeRenderers` | {'int': 4473} |
| `chromeTabs` | {'int': 4473} |
| `chromeTabsProbedProfiles` | {'int': 4473} |
| `chromeUtilityPssKb` | {'int': 4473} |
| `desktopPssKb` | {'int': 4473} |
| `hostPssKb` | {'int': 4473} |
| `kind` | {'str': 4473} |
| `memAvailableKb` | {'int': 4473} |
| `memTotalKb` | {'int': 4473} |
| `otherPssKb` | {'int': 4473} |
| `processes` | {'int': 4473} |
| `pssFallbackProcesses` | {'int': 4473} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
