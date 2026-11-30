# sandbox_telemetry_parse — 2026-11-30 08:02:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1768900 lines=3916
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3908 |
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
| `chromeBrowserPssKb` | {'int': 3908} |
| `chromeGpuPssKb` | {'int': 3908} |
| `chromeOtherPssKb` | {'int': 3908} |
| `chromeProcesses` | {'int': 3908} |
| `chromeProfiles` | {'int': 3908} |
| `chromeRendererMaxPssKb` | {'int': 3908} |
| `chromeRendererPssKb` | {'int': 3908} |
| `chromeRenderers` | {'int': 3908} |
| `chromeTabs` | {'int': 3908} |
| `chromeTabsProbedProfiles` | {'int': 3908} |
| `chromeUtilityPssKb` | {'int': 3908} |
| `desktopPssKb` | {'int': 3908} |
| `hostPssKb` | {'int': 3908} |
| `kind` | {'str': 3908} |
| `memAvailableKb` | {'int': 3908} |
| `memTotalKb` | {'int': 3908} |
| `otherPssKb` | {'int': 3908} |
| `processes` | {'int': 3908} |
| `pssFallbackProcesses` | {'int': 3908} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
