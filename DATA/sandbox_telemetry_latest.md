# sandbox_telemetry_parse — 2026-12-08 09:33:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2690082 lines=5956
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5944 |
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
| `chromeBrowserPssKb` | {'int': 5944} |
| `chromeGpuPssKb` | {'int': 5944} |
| `chromeOtherPssKb` | {'int': 5944} |
| `chromeProcesses` | {'int': 5944} |
| `chromeProfiles` | {'int': 5944} |
| `chromeRendererMaxPssKb` | {'int': 5944} |
| `chromeRendererPssKb` | {'int': 5944} |
| `chromeRenderers` | {'int': 5944} |
| `chromeTabs` | {'int': 5944} |
| `chromeTabsProbedProfiles` | {'int': 5944} |
| `chromeUtilityPssKb` | {'int': 5944} |
| `desktopPssKb` | {'int': 5944} |
| `hostPssKb` | {'int': 5944} |
| `kind` | {'str': 5944} |
| `memAvailableKb` | {'int': 5944} |
| `memTotalKb` | {'int': 5944} |
| `otherPssKb` | {'int': 5944} |
| `processes` | {'int': 5944} |
| `pssFallbackProcesses` | {'int': 5944} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
