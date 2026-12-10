# sandbox_telemetry_parse — 2026-12-10 19:26:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3848077 lines=8520
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8502 |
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
| `chromeBrowserPssKb` | {'int': 8502} |
| `chromeGpuPssKb` | {'int': 8502} |
| `chromeOtherPssKb` | {'int': 8502} |
| `chromeProcesses` | {'int': 8502} |
| `chromeProfiles` | {'int': 8502} |
| `chromeRendererMaxPssKb` | {'int': 8502} |
| `chromeRendererPssKb` | {'int': 8502} |
| `chromeRenderers` | {'int': 8502} |
| `chromeTabs` | {'int': 8502} |
| `chromeTabsProbedProfiles` | {'int': 8502} |
| `chromeUtilityPssKb` | {'int': 8502} |
| `desktopPssKb` | {'int': 8502} |
| `hostPssKb` | {'int': 8502} |
| `kind` | {'str': 8502} |
| `memAvailableKb` | {'int': 8502} |
| `memTotalKb` | {'int': 8502} |
| `otherPssKb` | {'int': 8502} |
| `processes` | {'int': 8502} |
| `pssFallbackProcesses` | {'int': 8502} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
