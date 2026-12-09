# sandbox_telemetry_parse — 2026-12-09 06:23:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3098719 lines=6861
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6847 |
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
| `chromeBrowserPssKb` | {'int': 6847} |
| `chromeGpuPssKb` | {'int': 6847} |
| `chromeOtherPssKb` | {'int': 6847} |
| `chromeProcesses` | {'int': 6847} |
| `chromeProfiles` | {'int': 6847} |
| `chromeRendererMaxPssKb` | {'int': 6847} |
| `chromeRendererPssKb` | {'int': 6847} |
| `chromeRenderers` | {'int': 6847} |
| `chromeTabs` | {'int': 6847} |
| `chromeTabsProbedProfiles` | {'int': 6847} |
| `chromeUtilityPssKb` | {'int': 6847} |
| `desktopPssKb` | {'int': 6847} |
| `hostPssKb` | {'int': 6847} |
| `kind` | {'str': 6847} |
| `memAvailableKb` | {'int': 6847} |
| `memTotalKb` | {'int': 6847} |
| `otherPssKb` | {'int': 6847} |
| `processes` | {'int': 6847} |
| `pssFallbackProcesses` | {'int': 6847} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
