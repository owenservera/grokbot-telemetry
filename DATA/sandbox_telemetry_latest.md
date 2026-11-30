# sandbox_telemetry_parse — 2026-11-30 01:35:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1649949 lines=3653
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3645 |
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
| `chromeBrowserPssKb` | {'int': 3645} |
| `chromeGpuPssKb` | {'int': 3645} |
| `chromeOtherPssKb` | {'int': 3645} |
| `chromeProcesses` | {'int': 3645} |
| `chromeProfiles` | {'int': 3645} |
| `chromeRendererMaxPssKb` | {'int': 3645} |
| `chromeRendererPssKb` | {'int': 3645} |
| `chromeRenderers` | {'int': 3645} |
| `chromeTabs` | {'int': 3645} |
| `chromeTabsProbedProfiles` | {'int': 3645} |
| `chromeUtilityPssKb` | {'int': 3645} |
| `desktopPssKb` | {'int': 3645} |
| `hostPssKb` | {'int': 3645} |
| `kind` | {'str': 3645} |
| `memAvailableKb` | {'int': 3645} |
| `memTotalKb` | {'int': 3645} |
| `otherPssKb` | {'int': 3645} |
| `processes` | {'int': 3645} |
| `pssFallbackProcesses` | {'int': 3645} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
