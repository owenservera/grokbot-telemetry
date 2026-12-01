# sandbox_telemetry_parse — 2026-12-01 15:12:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2367757 lines=5240
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5232 |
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
| `chromeBrowserPssKb` | {'int': 5232} |
| `chromeGpuPssKb` | {'int': 5232} |
| `chromeOtherPssKb` | {'int': 5232} |
| `chromeProcesses` | {'int': 5232} |
| `chromeProfiles` | {'int': 5232} |
| `chromeRendererMaxPssKb` | {'int': 5232} |
| `chromeRendererPssKb` | {'int': 5232} |
| `chromeRenderers` | {'int': 5232} |
| `chromeTabs` | {'int': 5232} |
| `chromeTabsProbedProfiles` | {'int': 5232} |
| `chromeUtilityPssKb` | {'int': 5232} |
| `desktopPssKb` | {'int': 5232} |
| `hostPssKb` | {'int': 5232} |
| `kind` | {'str': 5232} |
| `memAvailableKb` | {'int': 5232} |
| `memTotalKb` | {'int': 5232} |
| `otherPssKb` | {'int': 5232} |
| `processes` | {'int': 5232} |
| `pssFallbackProcesses` | {'int': 5232} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
