# sandbox_telemetry_parse — 2026-12-04 23:15:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1092733 lines=2426
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2414 |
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
| `chromeBrowserPssKb` | {'int': 2414} |
| `chromeGpuPssKb` | {'int': 2414} |
| `chromeOtherPssKb` | {'int': 2414} |
| `chromeProcesses` | {'int': 2414} |
| `chromeProfiles` | {'int': 2414} |
| `chromeRendererMaxPssKb` | {'int': 2414} |
| `chromeRendererPssKb` | {'int': 2414} |
| `chromeRenderers` | {'int': 2414} |
| `chromeTabs` | {'int': 2414} |
| `chromeTabsProbedProfiles` | {'int': 2414} |
| `chromeUtilityPssKb` | {'int': 2414} |
| `desktopPssKb` | {'int': 2414} |
| `hostPssKb` | {'int': 2414} |
| `kind` | {'str': 2414} |
| `memAvailableKb` | {'int': 2414} |
| `memTotalKb` | {'int': 2414} |
| `otherPssKb` | {'int': 2414} |
| `processes` | {'int': 2414} |
| `pssFallbackProcesses` | {'int': 2414} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
