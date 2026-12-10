# sandbox_telemetry_parse — 2026-12-10 06:25:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3582982 lines=7933
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7917 |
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
| `chromeBrowserPssKb` | {'int': 7917} |
| `chromeGpuPssKb` | {'int': 7917} |
| `chromeOtherPssKb` | {'int': 7917} |
| `chromeProcesses` | {'int': 7917} |
| `chromeProfiles` | {'int': 7917} |
| `chromeRendererMaxPssKb` | {'int': 7917} |
| `chromeRendererPssKb` | {'int': 7917} |
| `chromeRenderers` | {'int': 7917} |
| `chromeTabs` | {'int': 7917} |
| `chromeTabsProbedProfiles` | {'int': 7917} |
| `chromeUtilityPssKb` | {'int': 7917} |
| `desktopPssKb` | {'int': 7917} |
| `hostPssKb` | {'int': 7917} |
| `kind` | {'str': 7917} |
| `memAvailableKb` | {'int': 7917} |
| `memTotalKb` | {'int': 7917} |
| `otherPssKb` | {'int': 7917} |
| `processes` | {'int': 7917} |
| `pssFallbackProcesses` | {'int': 7917} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
