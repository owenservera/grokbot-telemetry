# sandbox_telemetry_parse — 2026-11-29 20:49:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1555374 lines=3444
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3436 |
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
| `chromeBrowserPssKb` | {'int': 3436} |
| `chromeGpuPssKb` | {'int': 3436} |
| `chromeOtherPssKb` | {'int': 3436} |
| `chromeProcesses` | {'int': 3436} |
| `chromeProfiles` | {'int': 3436} |
| `chromeRendererMaxPssKb` | {'int': 3436} |
| `chromeRendererPssKb` | {'int': 3436} |
| `chromeRenderers` | {'int': 3436} |
| `chromeTabs` | {'int': 3436} |
| `chromeTabsProbedProfiles` | {'int': 3436} |
| `chromeUtilityPssKb` | {'int': 3436} |
| `desktopPssKb` | {'int': 3436} |
| `hostPssKb` | {'int': 3436} |
| `kind` | {'str': 3436} |
| `memAvailableKb` | {'int': 3436} |
| `memTotalKb` | {'int': 3436} |
| `otherPssKb` | {'int': 3436} |
| `processes` | {'int': 3436} |
| `pssFallbackProcesses` | {'int': 3436} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
