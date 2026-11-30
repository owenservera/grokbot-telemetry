# sandbox_telemetry_parse — 2026-11-30 20:31:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2020481 lines=4472
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4464 |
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
| `chromeBrowserPssKb` | {'int': 4464} |
| `chromeGpuPssKb` | {'int': 4464} |
| `chromeOtherPssKb` | {'int': 4464} |
| `chromeProcesses` | {'int': 4464} |
| `chromeProfiles` | {'int': 4464} |
| `chromeRendererMaxPssKb` | {'int': 4464} |
| `chromeRendererPssKb` | {'int': 4464} |
| `chromeRenderers` | {'int': 4464} |
| `chromeTabs` | {'int': 4464} |
| `chromeTabsProbedProfiles` | {'int': 4464} |
| `chromeUtilityPssKb` | {'int': 4464} |
| `desktopPssKb` | {'int': 4464} |
| `hostPssKb` | {'int': 4464} |
| `kind` | {'str': 4464} |
| `memAvailableKb` | {'int': 4464} |
| `memTotalKb` | {'int': 4464} |
| `otherPssKb` | {'int': 4464} |
| `processes` | {'int': 4464} |
| `pssFallbackProcesses` | {'int': 4464} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
