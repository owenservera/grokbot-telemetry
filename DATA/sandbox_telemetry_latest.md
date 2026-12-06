# sandbox_telemetry_parse — 2026-12-06 02:36:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1584718 lines=3514
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3502 |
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
| `chromeBrowserPssKb` | {'int': 3502} |
| `chromeGpuPssKb` | {'int': 3502} |
| `chromeOtherPssKb` | {'int': 3502} |
| `chromeProcesses` | {'int': 3502} |
| `chromeProfiles` | {'int': 3502} |
| `chromeRendererMaxPssKb` | {'int': 3502} |
| `chromeRendererPssKb` | {'int': 3502} |
| `chromeRenderers` | {'int': 3502} |
| `chromeTabs` | {'int': 3502} |
| `chromeTabsProbedProfiles` | {'int': 3502} |
| `chromeUtilityPssKb` | {'int': 3502} |
| `desktopPssKb` | {'int': 3502} |
| `hostPssKb` | {'int': 3502} |
| `kind` | {'str': 3502} |
| `memAvailableKb` | {'int': 3502} |
| `memTotalKb` | {'int': 3502} |
| `otherPssKb` | {'int': 3502} |
| `processes` | {'int': 3502} |
| `pssFallbackProcesses` | {'int': 3502} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
