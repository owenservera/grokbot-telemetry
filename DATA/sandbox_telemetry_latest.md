# sandbox_telemetry_parse — 2026-11-30 02:41:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1668038 lines=3693
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3685 |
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
| `chromeBrowserPssKb` | {'int': 3685} |
| `chromeGpuPssKb` | {'int': 3685} |
| `chromeOtherPssKb` | {'int': 3685} |
| `chromeProcesses` | {'int': 3685} |
| `chromeProfiles` | {'int': 3685} |
| `chromeRendererMaxPssKb` | {'int': 3685} |
| `chromeRendererPssKb` | {'int': 3685} |
| `chromeRenderers` | {'int': 3685} |
| `chromeTabs` | {'int': 3685} |
| `chromeTabsProbedProfiles` | {'int': 3685} |
| `chromeUtilityPssKb` | {'int': 3685} |
| `desktopPssKb` | {'int': 3685} |
| `hostPssKb` | {'int': 3685} |
| `kind` | {'str': 3685} |
| `memAvailableKb` | {'int': 3685} |
| `memTotalKb` | {'int': 3685} |
| `otherPssKb` | {'int': 3685} |
| `processes` | {'int': 3685} |
| `pssFallbackProcesses` | {'int': 3685} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
