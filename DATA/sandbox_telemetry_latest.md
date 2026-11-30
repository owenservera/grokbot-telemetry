# sandbox_telemetry_parse — 2026-11-30 13:47:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1880210 lines=4162
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4154 |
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
| `chromeBrowserPssKb` | {'int': 4154} |
| `chromeGpuPssKb` | {'int': 4154} |
| `chromeOtherPssKb` | {'int': 4154} |
| `chromeProcesses` | {'int': 4154} |
| `chromeProfiles` | {'int': 4154} |
| `chromeRendererMaxPssKb` | {'int': 4154} |
| `chromeRendererPssKb` | {'int': 4154} |
| `chromeRenderers` | {'int': 4154} |
| `chromeTabs` | {'int': 4154} |
| `chromeTabsProbedProfiles` | {'int': 4154} |
| `chromeUtilityPssKb` | {'int': 4154} |
| `desktopPssKb` | {'int': 4154} |
| `hostPssKb` | {'int': 4154} |
| `kind` | {'str': 4154} |
| `memAvailableKb` | {'int': 4154} |
| `memTotalKb` | {'int': 4154} |
| `otherPssKb` | {'int': 4154} |
| `processes` | {'int': 4154} |
| `pssFallbackProcesses` | {'int': 4154} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
