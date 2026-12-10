# sandbox_telemetry_parse — 2026-12-10 15:34:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3769583 lines=8345
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8329 |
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
| `chromeBrowserPssKb` | {'int': 8329} |
| `chromeGpuPssKb` | {'int': 8329} |
| `chromeOtherPssKb` | {'int': 8329} |
| `chromeProcesses` | {'int': 8329} |
| `chromeProfiles` | {'int': 8329} |
| `chromeRendererMaxPssKb` | {'int': 8329} |
| `chromeRendererPssKb` | {'int': 8329} |
| `chromeRenderers` | {'int': 8329} |
| `chromeTabs` | {'int': 8329} |
| `chromeTabsProbedProfiles` | {'int': 8329} |
| `chromeUtilityPssKb` | {'int': 8329} |
| `desktopPssKb` | {'int': 8329} |
| `hostPssKb` | {'int': 8329} |
| `kind` | {'str': 8329} |
| `memAvailableKb` | {'int': 8329} |
| `memTotalKb` | {'int': 8329} |
| `otherPssKb` | {'int': 8329} |
| `processes` | {'int': 8329} |
| `pssFallbackProcesses` | {'int': 8329} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
