# sandbox_telemetry_parse — 2026-12-07 21:59:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2438872 lines=5401
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5389 |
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
| `chromeBrowserPssKb` | {'int': 5389} |
| `chromeGpuPssKb` | {'int': 5389} |
| `chromeOtherPssKb` | {'int': 5389} |
| `chromeProcesses` | {'int': 5389} |
| `chromeProfiles` | {'int': 5389} |
| `chromeRendererMaxPssKb` | {'int': 5389} |
| `chromeRendererPssKb` | {'int': 5389} |
| `chromeRenderers` | {'int': 5389} |
| `chromeTabs` | {'int': 5389} |
| `chromeTabsProbedProfiles` | {'int': 5389} |
| `chromeUtilityPssKb` | {'int': 5389} |
| `desktopPssKb` | {'int': 5389} |
| `hostPssKb` | {'int': 5389} |
| `kind` | {'str': 5389} |
| `memAvailableKb` | {'int': 5389} |
| `memTotalKb` | {'int': 5389} |
| `otherPssKb` | {'int': 5389} |
| `processes` | {'int': 5389} |
| `pssFallbackProcesses` | {'int': 5389} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
