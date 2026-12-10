# sandbox_telemetry_parse — 2026-12-10 14:24:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3746031 lines=8293
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8277 |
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
| `chromeBrowserPssKb` | {'int': 8277} |
| `chromeGpuPssKb` | {'int': 8277} |
| `chromeOtherPssKb` | {'int': 8277} |
| `chromeProcesses` | {'int': 8277} |
| `chromeProfiles` | {'int': 8277} |
| `chromeRendererMaxPssKb` | {'int': 8277} |
| `chromeRendererPssKb` | {'int': 8277} |
| `chromeRenderers` | {'int': 8277} |
| `chromeTabs` | {'int': 8277} |
| `chromeTabsProbedProfiles` | {'int': 8277} |
| `chromeUtilityPssKb` | {'int': 8277} |
| `desktopPssKb` | {'int': 8277} |
| `hostPssKb` | {'int': 8277} |
| `kind` | {'str': 8277} |
| `memAvailableKb` | {'int': 8277} |
| `memTotalKb` | {'int': 8277} |
| `otherPssKb` | {'int': 8277} |
| `processes` | {'int': 8277} |
| `pssFallbackProcesses` | {'int': 8277} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
