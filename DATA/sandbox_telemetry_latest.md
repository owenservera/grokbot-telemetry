# sandbox_telemetry_parse — 2026-12-11 01:34:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3972631 lines=8795
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8777 |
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
| `chromeBrowserPssKb` | {'int': 8777} |
| `chromeGpuPssKb` | {'int': 8777} |
| `chromeOtherPssKb` | {'int': 8777} |
| `chromeProcesses` | {'int': 8777} |
| `chromeProfiles` | {'int': 8777} |
| `chromeRendererMaxPssKb` | {'int': 8777} |
| `chromeRendererPssKb` | {'int': 8777} |
| `chromeRenderers` | {'int': 8777} |
| `chromeTabs` | {'int': 8777} |
| `chromeTabsProbedProfiles` | {'int': 8777} |
| `chromeUtilityPssKb` | {'int': 8777} |
| `desktopPssKb` | {'int': 8777} |
| `hostPssKb` | {'int': 8777} |
| `kind` | {'str': 8777} |
| `memAvailableKb` | {'int': 8777} |
| `memTotalKb` | {'int': 8777} |
| `otherPssKb` | {'int': 8777} |
| `processes` | {'int': 8777} |
| `pssFallbackProcesses` | {'int': 8777} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
