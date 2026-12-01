# sandbox_telemetry_parse — 2026-12-01 16:44:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2395052 lines=5302
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5292 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5292} |
| `chromeGpuPssKb` | {'int': 5292} |
| `chromeOtherPssKb` | {'int': 5292} |
| `chromeProcesses` | {'int': 5292} |
| `chromeProfiles` | {'int': 5292} |
| `chromeRendererMaxPssKb` | {'int': 5292} |
| `chromeRendererPssKb` | {'int': 5292} |
| `chromeRenderers` | {'int': 5292} |
| `chromeTabs` | {'int': 5292} |
| `chromeTabsProbedProfiles` | {'int': 5292} |
| `chromeUtilityPssKb` | {'int': 5292} |
| `desktopPssKb` | {'int': 5292} |
| `hostPssKb` | {'int': 5292} |
| `kind` | {'str': 5292} |
| `memAvailableKb` | {'int': 5292} |
| `memTotalKb` | {'int': 5292} |
| `otherPssKb` | {'int': 5292} |
| `processes` | {'int': 5292} |
| `pssFallbackProcesses` | {'int': 5292} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
