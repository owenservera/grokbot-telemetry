# sandbox_telemetry_parse — 2026-11-29 12:42:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1393311 lines=3086
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3078 |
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
| `chromeBrowserPssKb` | {'int': 3078} |
| `chromeGpuPssKb` | {'int': 3078} |
| `chromeOtherPssKb` | {'int': 3078} |
| `chromeProcesses` | {'int': 3078} |
| `chromeProfiles` | {'int': 3078} |
| `chromeRendererMaxPssKb` | {'int': 3078} |
| `chromeRendererPssKb` | {'int': 3078} |
| `chromeRenderers` | {'int': 3078} |
| `chromeTabs` | {'int': 3078} |
| `chromeTabsProbedProfiles` | {'int': 3078} |
| `chromeUtilityPssKb` | {'int': 3078} |
| `desktopPssKb` | {'int': 3078} |
| `hostPssKb` | {'int': 3078} |
| `kind` | {'str': 3078} |
| `memAvailableKb` | {'int': 3078} |
| `memTotalKb` | {'int': 3078} |
| `otherPssKb` | {'int': 3078} |
| `processes` | {'int': 3078} |
| `pssFallbackProcesses` | {'int': 3078} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
