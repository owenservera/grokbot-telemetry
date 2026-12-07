# sandbox_telemetry_parse — 2026-12-07 11:49:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2240514 lines=4963
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4951 |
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
| `chromeBrowserPssKb` | {'int': 4951} |
| `chromeGpuPssKb` | {'int': 4951} |
| `chromeOtherPssKb` | {'int': 4951} |
| `chromeProcesses` | {'int': 4951} |
| `chromeProfiles` | {'int': 4951} |
| `chromeRendererMaxPssKb` | {'int': 4951} |
| `chromeRendererPssKb` | {'int': 4951} |
| `chromeRenderers` | {'int': 4951} |
| `chromeTabs` | {'int': 4951} |
| `chromeTabsProbedProfiles` | {'int': 4951} |
| `chromeUtilityPssKb` | {'int': 4951} |
| `desktopPssKb` | {'int': 4951} |
| `hostPssKb` | {'int': 4951} |
| `kind` | {'str': 4951} |
| `memAvailableKb` | {'int': 4951} |
| `memTotalKb` | {'int': 4951} |
| `otherPssKb` | {'int': 4951} |
| `processes` | {'int': 4951} |
| `pssFallbackProcesses` | {'int': 4951} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
