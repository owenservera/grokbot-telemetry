# sandbox_telemetry_parse — 2026-12-10 22:14:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3906957 lines=8650
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8632 |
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
| `chromeBrowserPssKb` | {'int': 8632} |
| `chromeGpuPssKb` | {'int': 8632} |
| `chromeOtherPssKb` | {'int': 8632} |
| `chromeProcesses` | {'int': 8632} |
| `chromeProfiles` | {'int': 8632} |
| `chromeRendererMaxPssKb` | {'int': 8632} |
| `chromeRendererPssKb` | {'int': 8632} |
| `chromeRenderers` | {'int': 8632} |
| `chromeTabs` | {'int': 8632} |
| `chromeTabsProbedProfiles` | {'int': 8632} |
| `chromeUtilityPssKb` | {'int': 8632} |
| `desktopPssKb` | {'int': 8632} |
| `hostPssKb` | {'int': 8632} |
| `kind` | {'str': 8632} |
| `memAvailableKb` | {'int': 8632} |
| `memTotalKb` | {'int': 8632} |
| `otherPssKb` | {'int': 8632} |
| `processes` | {'int': 8632} |
| `pssFallbackProcesses` | {'int': 8632} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
