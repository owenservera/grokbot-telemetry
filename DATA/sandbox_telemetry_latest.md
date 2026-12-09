# sandbox_telemetry_parse — 2026-12-09 07:58:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3131275 lines=6933
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6919 |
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
| `chromeBrowserPssKb` | {'int': 6919} |
| `chromeGpuPssKb` | {'int': 6919} |
| `chromeOtherPssKb` | {'int': 6919} |
| `chromeProcesses` | {'int': 6919} |
| `chromeProfiles` | {'int': 6919} |
| `chromeRendererMaxPssKb` | {'int': 6919} |
| `chromeRendererPssKb` | {'int': 6919} |
| `chromeRenderers` | {'int': 6919} |
| `chromeTabs` | {'int': 6919} |
| `chromeTabsProbedProfiles` | {'int': 6919} |
| `chromeUtilityPssKb` | {'int': 6919} |
| `desktopPssKb` | {'int': 6919} |
| `hostPssKb` | {'int': 6919} |
| `kind` | {'str': 6919} |
| `memAvailableKb` | {'int': 6919} |
| `memTotalKb` | {'int': 6919} |
| `otherPssKb` | {'int': 6919} |
| `processes` | {'int': 6919} |
| `pssFallbackProcesses` | {'int': 6919} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
