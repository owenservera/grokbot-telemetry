# sandbox_telemetry_parse — 2026-12-05 11:41:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1307495 lines=2901
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2889 |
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
| `chromeBrowserPssKb` | {'int': 2889} |
| `chromeGpuPssKb` | {'int': 2889} |
| `chromeOtherPssKb` | {'int': 2889} |
| `chromeProcesses` | {'int': 2889} |
| `chromeProfiles` | {'int': 2889} |
| `chromeRendererMaxPssKb` | {'int': 2889} |
| `chromeRendererPssKb` | {'int': 2889} |
| `chromeRenderers` | {'int': 2889} |
| `chromeTabs` | {'int': 2889} |
| `chromeTabsProbedProfiles` | {'int': 2889} |
| `chromeUtilityPssKb` | {'int': 2889} |
| `desktopPssKb` | {'int': 2889} |
| `hostPssKb` | {'int': 2889} |
| `kind` | {'str': 2889} |
| `memAvailableKb` | {'int': 2889} |
| `memTotalKb` | {'int': 2889} |
| `otherPssKb` | {'int': 2889} |
| `processes` | {'int': 2889} |
| `pssFallbackProcesses` | {'int': 2889} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
