# sandbox_telemetry_parse — 2026-12-07 20:53:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2419394 lines=5358
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5346 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 5346} |
| `chromeGpuPssKb` | {'int': 5346} |
| `chromeOtherPssKb` | {'int': 5346} |
| `chromeProcesses` | {'int': 5346} |
| `chromeProfiles` | {'int': 5346} |
| `chromeRendererMaxPssKb` | {'int': 5346} |
| `chromeRendererPssKb` | {'int': 5346} |
| `chromeRenderers` | {'int': 5346} |
| `chromeTabs` | {'int': 5346} |
| `chromeTabsProbedProfiles` | {'int': 5346} |
| `chromeUtilityPssKb` | {'int': 5346} |
| `desktopPssKb` | {'int': 5346} |
| `hostPssKb` | {'int': 5346} |
| `kind` | {'str': 5346} |
| `memAvailableKb` | {'int': 5346} |
| `memTotalKb` | {'int': 5346} |
| `otherPssKb` | {'int': 5346} |
| `processes` | {'int': 5346} |
| `pssFallbackProcesses` | {'int': 5346} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
