# sandbox_telemetry_parse — 2026-12-08 03:04:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2554330 lines=5656
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5644 |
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
| `chromeBrowserPssKb` | {'int': 5644} |
| `chromeGpuPssKb` | {'int': 5644} |
| `chromeOtherPssKb` | {'int': 5644} |
| `chromeProcesses` | {'int': 5644} |
| `chromeProfiles` | {'int': 5644} |
| `chromeRendererMaxPssKb` | {'int': 5644} |
| `chromeRendererPssKb` | {'int': 5644} |
| `chromeRenderers` | {'int': 5644} |
| `chromeTabs` | {'int': 5644} |
| `chromeTabsProbedProfiles` | {'int': 5644} |
| `chromeUtilityPssKb` | {'int': 5644} |
| `desktopPssKb` | {'int': 5644} |
| `hostPssKb` | {'int': 5644} |
| `kind` | {'str': 5644} |
| `memAvailableKb` | {'int': 5644} |
| `memTotalKb` | {'int': 5644} |
| `otherPssKb` | {'int': 5644} |
| `processes` | {'int': 5644} |
| `pssFallbackProcesses` | {'int': 5644} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
