# sandbox_telemetry_parse — 2026-12-10 09:59:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3657257 lines=8097
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8081 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 8081} |
| `chromeGpuPssKb` | {'int': 8081} |
| `chromeOtherPssKb` | {'int': 8081} |
| `chromeProcesses` | {'int': 8081} |
| `chromeProfiles` | {'int': 8081} |
| `chromeRendererMaxPssKb` | {'int': 8081} |
| `chromeRendererPssKb` | {'int': 8081} |
| `chromeRenderers` | {'int': 8081} |
| `chromeTabs` | {'int': 8081} |
| `chromeTabsProbedProfiles` | {'int': 8081} |
| `chromeUtilityPssKb` | {'int': 8081} |
| `desktopPssKb` | {'int': 8081} |
| `hostPssKb` | {'int': 8081} |
| `kind` | {'str': 8081} |
| `memAvailableKb` | {'int': 8081} |
| `memTotalKb` | {'int': 8081} |
| `otherPssKb` | {'int': 8081} |
| `processes` | {'int': 8081} |
| `pssFallbackProcesses` | {'int': 8081} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
