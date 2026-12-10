# sandbox_telemetry_parse — 2026-12-10 20:54:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3880234 lines=8591
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8573 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8573} |
| `chromeGpuPssKb` | {'int': 8573} |
| `chromeOtherPssKb` | {'int': 8573} |
| `chromeProcesses` | {'int': 8573} |
| `chromeProfiles` | {'int': 8573} |
| `chromeRendererMaxPssKb` | {'int': 8573} |
| `chromeRendererPssKb` | {'int': 8573} |
| `chromeRenderers` | {'int': 8573} |
| `chromeTabs` | {'int': 8573} |
| `chromeTabsProbedProfiles` | {'int': 8573} |
| `chromeUtilityPssKb` | {'int': 8573} |
| `desktopPssKb` | {'int': 8573} |
| `hostPssKb` | {'int': 8573} |
| `kind` | {'str': 8573} |
| `memAvailableKb` | {'int': 8573} |
| `memTotalKb` | {'int': 8573} |
| `otherPssKb` | {'int': 8573} |
| `processes` | {'int': 8573} |
| `pssFallbackProcesses` | {'int': 8573} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
