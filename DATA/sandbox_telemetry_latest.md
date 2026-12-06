# sandbox_telemetry_parse — 2026-12-06 07:06:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1663850 lines=3689
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3677 |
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
| `chromeBrowserPssKb` | {'int': 3677} |
| `chromeGpuPssKb` | {'int': 3677} |
| `chromeOtherPssKb` | {'int': 3677} |
| `chromeProcesses` | {'int': 3677} |
| `chromeProfiles` | {'int': 3677} |
| `chromeRendererMaxPssKb` | {'int': 3677} |
| `chromeRendererPssKb` | {'int': 3677} |
| `chromeRenderers` | {'int': 3677} |
| `chromeTabs` | {'int': 3677} |
| `chromeTabsProbedProfiles` | {'int': 3677} |
| `chromeUtilityPssKb` | {'int': 3677} |
| `desktopPssKb` | {'int': 3677} |
| `hostPssKb` | {'int': 3677} |
| `kind` | {'str': 3677} |
| `memAvailableKb` | {'int': 3677} |
| `memTotalKb` | {'int': 3677} |
| `otherPssKb` | {'int': 3677} |
| `processes` | {'int': 3677} |
| `pssFallbackProcesses` | {'int': 3677} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
