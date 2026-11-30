# sandbox_telemetry_parse — 2026-11-30 04:08:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1694273 lines=3751
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3743 |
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
| `chromeBrowserPssKb` | {'int': 3743} |
| `chromeGpuPssKb` | {'int': 3743} |
| `chromeOtherPssKb` | {'int': 3743} |
| `chromeProcesses` | {'int': 3743} |
| `chromeProfiles` | {'int': 3743} |
| `chromeRendererMaxPssKb` | {'int': 3743} |
| `chromeRendererPssKb` | {'int': 3743} |
| `chromeRenderers` | {'int': 3743} |
| `chromeTabs` | {'int': 3743} |
| `chromeTabsProbedProfiles` | {'int': 3743} |
| `chromeUtilityPssKb` | {'int': 3743} |
| `desktopPssKb` | {'int': 3743} |
| `hostPssKb` | {'int': 3743} |
| `kind` | {'str': 3743} |
| `memAvailableKb` | {'int': 3743} |
| `memTotalKb` | {'int': 3743} |
| `otherPssKb` | {'int': 3743} |
| `processes` | {'int': 3743} |
| `pssFallbackProcesses` | {'int': 3743} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
