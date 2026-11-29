# sandbox_telemetry_parse — 2026-11-29 17:00:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1481123 lines=3280
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3272 |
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
| `chromeBrowserPssKb` | {'int': 3272} |
| `chromeGpuPssKb` | {'int': 3272} |
| `chromeOtherPssKb` | {'int': 3272} |
| `chromeProcesses` | {'int': 3272} |
| `chromeProfiles` | {'int': 3272} |
| `chromeRendererMaxPssKb` | {'int': 3272} |
| `chromeRendererPssKb` | {'int': 3272} |
| `chromeRenderers` | {'int': 3272} |
| `chromeTabs` | {'int': 3272} |
| `chromeTabsProbedProfiles` | {'int': 3272} |
| `chromeUtilityPssKb` | {'int': 3272} |
| `desktopPssKb` | {'int': 3272} |
| `hostPssKb` | {'int': 3272} |
| `kind` | {'str': 3272} |
| `memAvailableKb` | {'int': 3272} |
| `memTotalKb` | {'int': 3272} |
| `otherPssKb` | {'int': 3272} |
| `processes` | {'int': 3272} |
| `pssFallbackProcesses` | {'int': 3272} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
