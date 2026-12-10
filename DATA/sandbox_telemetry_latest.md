# sandbox_telemetry_parse — 2026-12-10 17:29:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3809131 lines=8434
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8416 |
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
| `chromeBrowserPssKb` | {'int': 8416} |
| `chromeGpuPssKb` | {'int': 8416} |
| `chromeOtherPssKb` | {'int': 8416} |
| `chromeProcesses` | {'int': 8416} |
| `chromeProfiles` | {'int': 8416} |
| `chromeRendererMaxPssKb` | {'int': 8416} |
| `chromeRendererPssKb` | {'int': 8416} |
| `chromeRenderers` | {'int': 8416} |
| `chromeTabs` | {'int': 8416} |
| `chromeTabsProbedProfiles` | {'int': 8416} |
| `chromeUtilityPssKb` | {'int': 8416} |
| `desktopPssKb` | {'int': 8416} |
| `hostPssKb` | {'int': 8416} |
| `kind` | {'str': 8416} |
| `memAvailableKb` | {'int': 8416} |
| `memTotalKb` | {'int': 8416} |
| `otherPssKb` | {'int': 8416} |
| `processes` | {'int': 8416} |
| `pssFallbackProcesses` | {'int': 8416} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
