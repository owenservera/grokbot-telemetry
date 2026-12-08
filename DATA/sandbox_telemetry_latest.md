# sandbox_telemetry_parse — 2026-12-08 14:07:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2785077 lines=6166
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6154 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6154} |
| `chromeGpuPssKb` | {'int': 6154} |
| `chromeOtherPssKb` | {'int': 6154} |
| `chromeProcesses` | {'int': 6154} |
| `chromeProfiles` | {'int': 6154} |
| `chromeRendererMaxPssKb` | {'int': 6154} |
| `chromeRendererPssKb` | {'int': 6154} |
| `chromeRenderers` | {'int': 6154} |
| `chromeTabs` | {'int': 6154} |
| `chromeTabsProbedProfiles` | {'int': 6154} |
| `chromeUtilityPssKb` | {'int': 6154} |
| `desktopPssKb` | {'int': 6154} |
| `hostPssKb` | {'int': 6154} |
| `kind` | {'str': 6154} |
| `memAvailableKb` | {'int': 6154} |
| `memTotalKb` | {'int': 6154} |
| `otherPssKb` | {'int': 6154} |
| `processes` | {'int': 6154} |
| `pssFallbackProcesses` | {'int': 6154} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
