# sandbox_telemetry_parse — 2026-12-01 19:06:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2434412 lines=5389
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5379 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5379} |
| `chromeGpuPssKb` | {'int': 5379} |
| `chromeOtherPssKb` | {'int': 5379} |
| `chromeProcesses` | {'int': 5379} |
| `chromeProfiles` | {'int': 5379} |
| `chromeRendererMaxPssKb` | {'int': 5379} |
| `chromeRendererPssKb` | {'int': 5379} |
| `chromeRenderers` | {'int': 5379} |
| `chromeTabs` | {'int': 5379} |
| `chromeTabsProbedProfiles` | {'int': 5379} |
| `chromeUtilityPssKb` | {'int': 5379} |
| `desktopPssKb` | {'int': 5379} |
| `hostPssKb` | {'int': 5379} |
| `kind` | {'str': 5379} |
| `memAvailableKb` | {'int': 5379} |
| `memTotalKb` | {'int': 5379} |
| `otherPssKb` | {'int': 5379} |
| `processes` | {'int': 5379} |
| `pssFallbackProcesses` | {'int': 5379} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
