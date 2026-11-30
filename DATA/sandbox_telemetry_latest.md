# sandbox_telemetry_parse — 2026-11-30 01:39:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1651305 lines=3656
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3648 |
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
| `chromeBrowserPssKb` | {'int': 3648} |
| `chromeGpuPssKb` | {'int': 3648} |
| `chromeOtherPssKb` | {'int': 3648} |
| `chromeProcesses` | {'int': 3648} |
| `chromeProfiles` | {'int': 3648} |
| `chromeRendererMaxPssKb` | {'int': 3648} |
| `chromeRendererPssKb` | {'int': 3648} |
| `chromeRenderers` | {'int': 3648} |
| `chromeTabs` | {'int': 3648} |
| `chromeTabsProbedProfiles` | {'int': 3648} |
| `chromeUtilityPssKb` | {'int': 3648} |
| `desktopPssKb` | {'int': 3648} |
| `hostPssKb` | {'int': 3648} |
| `kind` | {'str': 3648} |
| `memAvailableKb` | {'int': 3648} |
| `memTotalKb` | {'int': 3648} |
| `otherPssKb` | {'int': 3648} |
| `processes` | {'int': 3648} |
| `pssFallbackProcesses` | {'int': 3648} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
