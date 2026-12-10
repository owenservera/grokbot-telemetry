# sandbox_telemetry_parse — 2026-12-10 09:25:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3646844 lines=8074
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8058 |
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
| `chromeBrowserPssKb` | {'int': 8058} |
| `chromeGpuPssKb` | {'int': 8058} |
| `chromeOtherPssKb` | {'int': 8058} |
| `chromeProcesses` | {'int': 8058} |
| `chromeProfiles` | {'int': 8058} |
| `chromeRendererMaxPssKb` | {'int': 8058} |
| `chromeRendererPssKb` | {'int': 8058} |
| `chromeRenderers` | {'int': 8058} |
| `chromeTabs` | {'int': 8058} |
| `chromeTabsProbedProfiles` | {'int': 8058} |
| `chromeUtilityPssKb` | {'int': 8058} |
| `desktopPssKb` | {'int': 8058} |
| `hostPssKb` | {'int': 8058} |
| `kind` | {'str': 8058} |
| `memAvailableKb` | {'int': 8058} |
| `memTotalKb` | {'int': 8058} |
| `otherPssKb` | {'int': 8058} |
| `processes` | {'int': 8058} |
| `pssFallbackProcesses` | {'int': 8058} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
