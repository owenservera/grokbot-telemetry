# sandbox_telemetry_parse — 2026-12-09 16:06:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3293668 lines=7292
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7278 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 7278} |
| `chromeGpuPssKb` | {'int': 7278} |
| `chromeOtherPssKb` | {'int': 7278} |
| `chromeProcesses` | {'int': 7278} |
| `chromeProfiles` | {'int': 7278} |
| `chromeRendererMaxPssKb` | {'int': 7278} |
| `chromeRendererPssKb` | {'int': 7278} |
| `chromeRenderers` | {'int': 7278} |
| `chromeTabs` | {'int': 7278} |
| `chromeTabsProbedProfiles` | {'int': 7278} |
| `chromeUtilityPssKb` | {'int': 7278} |
| `desktopPssKb` | {'int': 7278} |
| `hostPssKb` | {'int': 7278} |
| `kind` | {'str': 7278} |
| `memAvailableKb` | {'int': 7278} |
| `memTotalKb` | {'int': 7278} |
| `otherPssKb` | {'int': 7278} |
| `processes` | {'int': 7278} |
| `pssFallbackProcesses` | {'int': 7278} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
