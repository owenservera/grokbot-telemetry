# sandbox_telemetry_parse — 2026-12-10 10:44:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3670392 lines=8126
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8110 |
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
| `chromeBrowserPssKb` | {'int': 8110} |
| `chromeGpuPssKb` | {'int': 8110} |
| `chromeOtherPssKb` | {'int': 8110} |
| `chromeProcesses` | {'int': 8110} |
| `chromeProfiles` | {'int': 8110} |
| `chromeRendererMaxPssKb` | {'int': 8110} |
| `chromeRendererPssKb` | {'int': 8110} |
| `chromeRenderers` | {'int': 8110} |
| `chromeTabs` | {'int': 8110} |
| `chromeTabsProbedProfiles` | {'int': 8110} |
| `chromeUtilityPssKb` | {'int': 8110} |
| `desktopPssKb` | {'int': 8110} |
| `hostPssKb` | {'int': 8110} |
| `kind` | {'str': 8110} |
| `memAvailableKb` | {'int': 8110} |
| `memTotalKb` | {'int': 8110} |
| `otherPssKb` | {'int': 8110} |
| `processes` | {'int': 8110} |
| `pssFallbackProcesses` | {'int': 8110} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
