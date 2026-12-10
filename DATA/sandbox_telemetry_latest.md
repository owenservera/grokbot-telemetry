# sandbox_telemetry_parse — 2026-12-10 15:11:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3762337 lines=8329
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8313 |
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
| `chromeBrowserPssKb` | {'int': 8313} |
| `chromeGpuPssKb` | {'int': 8313} |
| `chromeOtherPssKb` | {'int': 8313} |
| `chromeProcesses` | {'int': 8313} |
| `chromeProfiles` | {'int': 8313} |
| `chromeRendererMaxPssKb` | {'int': 8313} |
| `chromeRendererPssKb` | {'int': 8313} |
| `chromeRenderers` | {'int': 8313} |
| `chromeTabs` | {'int': 8313} |
| `chromeTabsProbedProfiles` | {'int': 8313} |
| `chromeUtilityPssKb` | {'int': 8313} |
| `desktopPssKb` | {'int': 8313} |
| `hostPssKb` | {'int': 8313} |
| `kind` | {'str': 8313} |
| `memAvailableKb` | {'int': 8313} |
| `memTotalKb` | {'int': 8313} |
| `otherPssKb` | {'int': 8313} |
| `processes` | {'int': 8313} |
| `pssFallbackProcesses` | {'int': 8313} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
