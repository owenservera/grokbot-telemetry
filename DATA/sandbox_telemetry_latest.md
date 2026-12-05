# sandbox_telemetry_parse — 2026-12-05 06:47:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1222947 lines=2714
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2702 |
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
| `chromeBrowserPssKb` | {'int': 2702} |
| `chromeGpuPssKb` | {'int': 2702} |
| `chromeOtherPssKb` | {'int': 2702} |
| `chromeProcesses` | {'int': 2702} |
| `chromeProfiles` | {'int': 2702} |
| `chromeRendererMaxPssKb` | {'int': 2702} |
| `chromeRendererPssKb` | {'int': 2702} |
| `chromeRenderers` | {'int': 2702} |
| `chromeTabs` | {'int': 2702} |
| `chromeTabsProbedProfiles` | {'int': 2702} |
| `chromeUtilityPssKb` | {'int': 2702} |
| `desktopPssKb` | {'int': 2702} |
| `hostPssKb` | {'int': 2702} |
| `kind` | {'str': 2702} |
| `memAvailableKb` | {'int': 2702} |
| `memTotalKb` | {'int': 2702} |
| `otherPssKb` | {'int': 2702} |
| `processes` | {'int': 2702} |
| `pssFallbackProcesses` | {'int': 2702} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
