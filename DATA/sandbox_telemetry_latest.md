# sandbox_telemetry_parse — 2026-11-29 05:47:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1242671 lines=2753
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2745 |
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
| `chromeBrowserPssKb` | {'int': 2745} |
| `chromeGpuPssKb` | {'int': 2745} |
| `chromeOtherPssKb` | {'int': 2745} |
| `chromeProcesses` | {'int': 2745} |
| `chromeProfiles` | {'int': 2745} |
| `chromeRendererMaxPssKb` | {'int': 2745} |
| `chromeRendererPssKb` | {'int': 2745} |
| `chromeRenderers` | {'int': 2745} |
| `chromeTabs` | {'int': 2745} |
| `chromeTabsProbedProfiles` | {'int': 2745} |
| `chromeUtilityPssKb` | {'int': 2745} |
| `desktopPssKb` | {'int': 2745} |
| `hostPssKb` | {'int': 2745} |
| `kind` | {'str': 2745} |
| `memAvailableKb` | {'int': 2745} |
| `memTotalKb` | {'int': 2745} |
| `otherPssKb` | {'int': 2745} |
| `processes` | {'int': 2745} |
| `pssFallbackProcesses` | {'int': 2745} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
