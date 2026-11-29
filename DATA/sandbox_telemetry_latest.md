# sandbox_telemetry_parse — 2026-11-30 00:48:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1635481 lines=3621
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3613 |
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
| `chromeBrowserPssKb` | {'int': 3613} |
| `chromeGpuPssKb` | {'int': 3613} |
| `chromeOtherPssKb` | {'int': 3613} |
| `chromeProcesses` | {'int': 3613} |
| `chromeProfiles` | {'int': 3613} |
| `chromeRendererMaxPssKb` | {'int': 3613} |
| `chromeRendererPssKb` | {'int': 3613} |
| `chromeRenderers` | {'int': 3613} |
| `chromeTabs` | {'int': 3613} |
| `chromeTabsProbedProfiles` | {'int': 3613} |
| `chromeUtilityPssKb` | {'int': 3613} |
| `desktopPssKb` | {'int': 3613} |
| `hostPssKb` | {'int': 3613} |
| `kind` | {'str': 3613} |
| `memAvailableKb` | {'int': 3613} |
| `memTotalKb` | {'int': 3613} |
| `otherPssKb` | {'int': 3613} |
| `processes` | {'int': 3613} |
| `pssFallbackProcesses` | {'int': 3613} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
