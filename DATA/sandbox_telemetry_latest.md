# sandbox_telemetry_parse — 2026-12-10 19:11:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3843096 lines=8509
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8491 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8491} |
| `chromeGpuPssKb` | {'int': 8491} |
| `chromeOtherPssKb` | {'int': 8491} |
| `chromeProcesses` | {'int': 8491} |
| `chromeProfiles` | {'int': 8491} |
| `chromeRendererMaxPssKb` | {'int': 8491} |
| `chromeRendererPssKb` | {'int': 8491} |
| `chromeRenderers` | {'int': 8491} |
| `chromeTabs` | {'int': 8491} |
| `chromeTabsProbedProfiles` | {'int': 8491} |
| `chromeUtilityPssKb` | {'int': 8491} |
| `desktopPssKb` | {'int': 8491} |
| `hostPssKb` | {'int': 8491} |
| `kind` | {'str': 8491} |
| `memAvailableKb` | {'int': 8491} |
| `memTotalKb` | {'int': 8491} |
| `otherPssKb` | {'int': 8491} |
| `processes` | {'int': 8491} |
| `pssFallbackProcesses` | {'int': 8491} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
