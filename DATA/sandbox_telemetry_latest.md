# sandbox_telemetry_parse — 2026-12-01 10:37:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2275053 lines=5035
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5027 |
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
| `chromeBrowserPssKb` | {'int': 5027} |
| `chromeGpuPssKb` | {'int': 5027} |
| `chromeOtherPssKb` | {'int': 5027} |
| `chromeProcesses` | {'int': 5027} |
| `chromeProfiles` | {'int': 5027} |
| `chromeRendererMaxPssKb` | {'int': 5027} |
| `chromeRendererPssKb` | {'int': 5027} |
| `chromeRenderers` | {'int': 5027} |
| `chromeTabs` | {'int': 5027} |
| `chromeTabsProbedProfiles` | {'int': 5027} |
| `chromeUtilityPssKb` | {'int': 5027} |
| `desktopPssKb` | {'int': 5027} |
| `hostPssKb` | {'int': 5027} |
| `kind` | {'str': 5027} |
| `memAvailableKb` | {'int': 5027} |
| `memTotalKb` | {'int': 5027} |
| `otherPssKb` | {'int': 5027} |
| `processes` | {'int': 5027} |
| `pssFallbackProcesses` | {'int': 5027} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
