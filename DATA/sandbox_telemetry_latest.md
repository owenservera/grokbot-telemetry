# sandbox_telemetry_parse — 2026-12-06 03:22:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1598283 lines=3544
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3532 |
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
| `chromeBrowserPssKb` | {'int': 3532} |
| `chromeGpuPssKb` | {'int': 3532} |
| `chromeOtherPssKb` | {'int': 3532} |
| `chromeProcesses` | {'int': 3532} |
| `chromeProfiles` | {'int': 3532} |
| `chromeRendererMaxPssKb` | {'int': 3532} |
| `chromeRendererPssKb` | {'int': 3532} |
| `chromeRenderers` | {'int': 3532} |
| `chromeTabs` | {'int': 3532} |
| `chromeTabsProbedProfiles` | {'int': 3532} |
| `chromeUtilityPssKb` | {'int': 3532} |
| `desktopPssKb` | {'int': 3532} |
| `hostPssKb` | {'int': 3532} |
| `kind` | {'str': 3532} |
| `memAvailableKb` | {'int': 3532} |
| `memTotalKb` | {'int': 3532} |
| `otherPssKb` | {'int': 3532} |
| `processes` | {'int': 3532} |
| `pssFallbackProcesses` | {'int': 3532} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
