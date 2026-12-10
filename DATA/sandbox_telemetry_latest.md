# sandbox_telemetry_parse — 2026-12-10 14:19:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3743766 lines=8288
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8272 |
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
| `chromeBrowserPssKb` | {'int': 8272} |
| `chromeGpuPssKb` | {'int': 8272} |
| `chromeOtherPssKb` | {'int': 8272} |
| `chromeProcesses` | {'int': 8272} |
| `chromeProfiles` | {'int': 8272} |
| `chromeRendererMaxPssKb` | {'int': 8272} |
| `chromeRendererPssKb` | {'int': 8272} |
| `chromeRenderers` | {'int': 8272} |
| `chromeTabs` | {'int': 8272} |
| `chromeTabsProbedProfiles` | {'int': 8272} |
| `chromeUtilityPssKb` | {'int': 8272} |
| `desktopPssKb` | {'int': 8272} |
| `hostPssKb` | {'int': 8272} |
| `kind` | {'str': 8272} |
| `memAvailableKb` | {'int': 8272} |
| `memTotalKb` | {'int': 8272} |
| `otherPssKb` | {'int': 8272} |
| `processes` | {'int': 8272} |
| `pssFallbackProcesses` | {'int': 8272} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
