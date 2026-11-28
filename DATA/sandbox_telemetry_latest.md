# sandbox_telemetry_parse — 2026-11-29 00:45:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1134515 lines=2514
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2506 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2506} |
| `chromeGpuPssKb` | {'int': 2506} |
| `chromeOtherPssKb` | {'int': 2506} |
| `chromeProcesses` | {'int': 2506} |
| `chromeProfiles` | {'int': 2506} |
| `chromeRendererMaxPssKb` | {'int': 2506} |
| `chromeRendererPssKb` | {'int': 2506} |
| `chromeRenderers` | {'int': 2506} |
| `chromeTabs` | {'int': 2506} |
| `chromeTabsProbedProfiles` | {'int': 2506} |
| `chromeUtilityPssKb` | {'int': 2506} |
| `desktopPssKb` | {'int': 2506} |
| `hostPssKb` | {'int': 2506} |
| `kind` | {'str': 2506} |
| `memAvailableKb` | {'int': 2506} |
| `memTotalKb` | {'int': 2506} |
| `otherPssKb` | {'int': 2506} |
| `processes` | {'int': 2506} |
| `pssFallbackProcesses` | {'int': 2506} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
