# sandbox_telemetry_parse — 2026-12-08 01:00:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2504518 lines=5546
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5534 |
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
| `chromeBrowserPssKb` | {'int': 5534} |
| `chromeGpuPssKb` | {'int': 5534} |
| `chromeOtherPssKb` | {'int': 5534} |
| `chromeProcesses` | {'int': 5534} |
| `chromeProfiles` | {'int': 5534} |
| `chromeRendererMaxPssKb` | {'int': 5534} |
| `chromeRendererPssKb` | {'int': 5534} |
| `chromeRenderers` | {'int': 5534} |
| `chromeTabs` | {'int': 5534} |
| `chromeTabsProbedProfiles` | {'int': 5534} |
| `chromeUtilityPssKb` | {'int': 5534} |
| `desktopPssKb` | {'int': 5534} |
| `hostPssKb` | {'int': 5534} |
| `kind` | {'str': 5534} |
| `memAvailableKb` | {'int': 5534} |
| `memTotalKb` | {'int': 5534} |
| `otherPssKb` | {'int': 5534} |
| `processes` | {'int': 5534} |
| `pssFallbackProcesses` | {'int': 5534} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
