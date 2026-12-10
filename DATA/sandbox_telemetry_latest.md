# sandbox_telemetry_parse — 2026-12-10 13:58:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3735160 lines=8269
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8253 |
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
| `chromeBrowserPssKb` | {'int': 8253} |
| `chromeGpuPssKb` | {'int': 8253} |
| `chromeOtherPssKb` | {'int': 8253} |
| `chromeProcesses` | {'int': 8253} |
| `chromeProfiles` | {'int': 8253} |
| `chromeRendererMaxPssKb` | {'int': 8253} |
| `chromeRendererPssKb` | {'int': 8253} |
| `chromeRenderers` | {'int': 8253} |
| `chromeTabs` | {'int': 8253} |
| `chromeTabsProbedProfiles` | {'int': 8253} |
| `chromeUtilityPssKb` | {'int': 8253} |
| `desktopPssKb` | {'int': 8253} |
| `hostPssKb` | {'int': 8253} |
| `kind` | {'str': 8253} |
| `memAvailableKb` | {'int': 8253} |
| `memTotalKb` | {'int': 8253} |
| `otherPssKb` | {'int': 8253} |
| `processes` | {'int': 8253} |
| `pssFallbackProcesses` | {'int': 8253} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
