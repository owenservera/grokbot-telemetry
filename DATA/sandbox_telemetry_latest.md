# sandbox_telemetry_parse — 2026-12-10 14:30:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3748295 lines=8298
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8282 |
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
| `chromeBrowserPssKb` | {'int': 8282} |
| `chromeGpuPssKb` | {'int': 8282} |
| `chromeOtherPssKb` | {'int': 8282} |
| `chromeProcesses` | {'int': 8282} |
| `chromeProfiles` | {'int': 8282} |
| `chromeRendererMaxPssKb` | {'int': 8282} |
| `chromeRendererPssKb` | {'int': 8282} |
| `chromeRenderers` | {'int': 8282} |
| `chromeTabs` | {'int': 8282} |
| `chromeTabsProbedProfiles` | {'int': 8282} |
| `chromeUtilityPssKb` | {'int': 8282} |
| `desktopPssKb` | {'int': 8282} |
| `hostPssKb` | {'int': 8282} |
| `kind` | {'str': 8282} |
| `memAvailableKb` | {'int': 8282} |
| `memTotalKb` | {'int': 8282} |
| `otherPssKb` | {'int': 8282} |
| `processes` | {'int': 8282} |
| `pssFallbackProcesses` | {'int': 8282} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
