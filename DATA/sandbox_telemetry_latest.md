# sandbox_telemetry_parse — 2026-11-30 07:46:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1763924 lines=3905
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3897 |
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
| `chromeBrowserPssKb` | {'int': 3897} |
| `chromeGpuPssKb` | {'int': 3897} |
| `chromeOtherPssKb` | {'int': 3897} |
| `chromeProcesses` | {'int': 3897} |
| `chromeProfiles` | {'int': 3897} |
| `chromeRendererMaxPssKb` | {'int': 3897} |
| `chromeRendererPssKb` | {'int': 3897} |
| `chromeRenderers` | {'int': 3897} |
| `chromeTabs` | {'int': 3897} |
| `chromeTabsProbedProfiles` | {'int': 3897} |
| `chromeUtilityPssKb` | {'int': 3897} |
| `desktopPssKb` | {'int': 3897} |
| `hostPssKb` | {'int': 3897} |
| `kind` | {'str': 3897} |
| `memAvailableKb` | {'int': 3897} |
| `memTotalKb` | {'int': 3897} |
| `otherPssKb` | {'int': 3897} |
| `processes` | {'int': 3897} |
| `pssFallbackProcesses` | {'int': 3897} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
