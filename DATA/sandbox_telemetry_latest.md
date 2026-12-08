# sandbox_telemetry_parse — 2026-12-08 11:47:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2739398 lines=6065
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6053 |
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
| `chromeBrowserPssKb` | {'int': 6053} |
| `chromeGpuPssKb` | {'int': 6053} |
| `chromeOtherPssKb` | {'int': 6053} |
| `chromeProcesses` | {'int': 6053} |
| `chromeProfiles` | {'int': 6053} |
| `chromeRendererMaxPssKb` | {'int': 6053} |
| `chromeRendererPssKb` | {'int': 6053} |
| `chromeRenderers` | {'int': 6053} |
| `chromeTabs` | {'int': 6053} |
| `chromeTabsProbedProfiles` | {'int': 6053} |
| `chromeUtilityPssKb` | {'int': 6053} |
| `desktopPssKb` | {'int': 6053} |
| `hostPssKb` | {'int': 6053} |
| `kind` | {'str': 6053} |
| `memAvailableKb` | {'int': 6053} |
| `memTotalKb` | {'int': 6053} |
| `otherPssKb` | {'int': 6053} |
| `processes` | {'int': 6053} |
| `pssFallbackProcesses` | {'int': 6053} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
