# sandbox_telemetry_parse — 2026-11-29 20:08:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1542254 lines=3415
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3407 |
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
| `chromeBrowserPssKb` | {'int': 3407} |
| `chromeGpuPssKb` | {'int': 3407} |
| `chromeOtherPssKb` | {'int': 3407} |
| `chromeProcesses` | {'int': 3407} |
| `chromeProfiles` | {'int': 3407} |
| `chromeRendererMaxPssKb` | {'int': 3407} |
| `chromeRendererPssKb` | {'int': 3407} |
| `chromeRenderers` | {'int': 3407} |
| `chromeTabs` | {'int': 3407} |
| `chromeTabsProbedProfiles` | {'int': 3407} |
| `chromeUtilityPssKb` | {'int': 3407} |
| `desktopPssKb` | {'int': 3407} |
| `hostPssKb` | {'int': 3407} |
| `kind` | {'str': 3407} |
| `memAvailableKb` | {'int': 3407} |
| `memTotalKb` | {'int': 3407} |
| `otherPssKb` | {'int': 3407} |
| `processes` | {'int': 3407} |
| `pssFallbackProcesses` | {'int': 3407} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
