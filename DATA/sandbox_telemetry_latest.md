# sandbox_telemetry_parse — 2026-12-05 21:23:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1481610 lines=3286
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3274 |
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
| `chromeBrowserPssKb` | {'int': 3274} |
| `chromeGpuPssKb` | {'int': 3274} |
| `chromeOtherPssKb` | {'int': 3274} |
| `chromeProcesses` | {'int': 3274} |
| `chromeProfiles` | {'int': 3274} |
| `chromeRendererMaxPssKb` | {'int': 3274} |
| `chromeRendererPssKb` | {'int': 3274} |
| `chromeRenderers` | {'int': 3274} |
| `chromeTabs` | {'int': 3274} |
| `chromeTabsProbedProfiles` | {'int': 3274} |
| `chromeUtilityPssKb` | {'int': 3274} |
| `desktopPssKb` | {'int': 3274} |
| `hostPssKb` | {'int': 3274} |
| `kind` | {'str': 3274} |
| `memAvailableKb` | {'int': 3274} |
| `memTotalKb` | {'int': 3274} |
| `otherPssKb` | {'int': 3274} |
| `processes` | {'int': 3274} |
| `pssFallbackProcesses` | {'int': 3274} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
