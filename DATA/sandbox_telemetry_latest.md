# sandbox_telemetry_parse — 2026-12-10 13:49:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3731990 lines=8262
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8246 |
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
| `chromeBrowserPssKb` | {'int': 8246} |
| `chromeGpuPssKb` | {'int': 8246} |
| `chromeOtherPssKb` | {'int': 8246} |
| `chromeProcesses` | {'int': 8246} |
| `chromeProfiles` | {'int': 8246} |
| `chromeRendererMaxPssKb` | {'int': 8246} |
| `chromeRendererPssKb` | {'int': 8246} |
| `chromeRenderers` | {'int': 8246} |
| `chromeTabs` | {'int': 8246} |
| `chromeTabsProbedProfiles` | {'int': 8246} |
| `chromeUtilityPssKb` | {'int': 8246} |
| `desktopPssKb` | {'int': 8246} |
| `hostPssKb` | {'int': 8246} |
| `kind` | {'str': 8246} |
| `memAvailableKb` | {'int': 8246} |
| `memTotalKb` | {'int': 8246} |
| `otherPssKb` | {'int': 8246} |
| `processes` | {'int': 8246} |
| `pssFallbackProcesses` | {'int': 8246} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
