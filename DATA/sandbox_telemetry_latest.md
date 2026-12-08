# sandbox_telemetry_parse — 2026-12-08 11:19:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2727173 lines=6038
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6026 |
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
| `chromeBrowserPssKb` | {'int': 6026} |
| `chromeGpuPssKb` | {'int': 6026} |
| `chromeOtherPssKb` | {'int': 6026} |
| `chromeProcesses` | {'int': 6026} |
| `chromeProfiles` | {'int': 6026} |
| `chromeRendererMaxPssKb` | {'int': 6026} |
| `chromeRendererPssKb` | {'int': 6026} |
| `chromeRenderers` | {'int': 6026} |
| `chromeTabs` | {'int': 6026} |
| `chromeTabsProbedProfiles` | {'int': 6026} |
| `chromeUtilityPssKb` | {'int': 6026} |
| `desktopPssKb` | {'int': 6026} |
| `hostPssKb` | {'int': 6026} |
| `kind` | {'str': 6026} |
| `memAvailableKb` | {'int': 6026} |
| `memTotalKb` | {'int': 6026} |
| `otherPssKb` | {'int': 6026} |
| `processes` | {'int': 6026} |
| `pssFallbackProcesses` | {'int': 6026} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
