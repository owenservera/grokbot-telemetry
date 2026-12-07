# sandbox_telemetry_parse — 2026-12-07 22:59:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2461067 lines=5450
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5438 |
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
| `chromeBrowserPssKb` | {'int': 5438} |
| `chromeGpuPssKb` | {'int': 5438} |
| `chromeOtherPssKb` | {'int': 5438} |
| `chromeProcesses` | {'int': 5438} |
| `chromeProfiles` | {'int': 5438} |
| `chromeRendererMaxPssKb` | {'int': 5438} |
| `chromeRendererPssKb` | {'int': 5438} |
| `chromeRenderers` | {'int': 5438} |
| `chromeTabs` | {'int': 5438} |
| `chromeTabsProbedProfiles` | {'int': 5438} |
| `chromeUtilityPssKb` | {'int': 5438} |
| `desktopPssKb` | {'int': 5438} |
| `hostPssKb` | {'int': 5438} |
| `kind` | {'str': 5438} |
| `memAvailableKb` | {'int': 5438} |
| `memTotalKb` | {'int': 5438} |
| `otherPssKb` | {'int': 5438} |
| `processes` | {'int': 5438} |
| `pssFallbackProcesses` | {'int': 5438} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
