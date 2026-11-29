# sandbox_telemetry_parse — 2026-11-29 18:27:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1509200 lines=3342
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3334 |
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
| `chromeBrowserPssKb` | {'int': 3334} |
| `chromeGpuPssKb` | {'int': 3334} |
| `chromeOtherPssKb` | {'int': 3334} |
| `chromeProcesses` | {'int': 3334} |
| `chromeProfiles` | {'int': 3334} |
| `chromeRendererMaxPssKb` | {'int': 3334} |
| `chromeRendererPssKb` | {'int': 3334} |
| `chromeRenderers` | {'int': 3334} |
| `chromeTabs` | {'int': 3334} |
| `chromeTabsProbedProfiles` | {'int': 3334} |
| `chromeUtilityPssKb` | {'int': 3334} |
| `desktopPssKb` | {'int': 3334} |
| `hostPssKb` | {'int': 3334} |
| `kind` | {'str': 3334} |
| `memAvailableKb` | {'int': 3334} |
| `memTotalKb` | {'int': 3334} |
| `otherPssKb` | {'int': 3334} |
| `processes` | {'int': 3334} |
| `pssFallbackProcesses` | {'int': 3334} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
