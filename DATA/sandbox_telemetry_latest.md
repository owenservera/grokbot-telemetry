# sandbox_telemetry_parse — 2026-12-03 08:12:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=336858 lines=753
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 743 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 743} |
| `chromeGpuPssKb` | {'int': 743} |
| `chromeOtherPssKb` | {'int': 743} |
| `chromeProcesses` | {'int': 743} |
| `chromeProfiles` | {'int': 743} |
| `chromeRendererMaxPssKb` | {'int': 743} |
| `chromeRendererPssKb` | {'int': 743} |
| `chromeRenderers` | {'int': 743} |
| `chromeTabs` | {'int': 743} |
| `chromeTabsProbedProfiles` | {'int': 743} |
| `chromeUtilityPssKb` | {'int': 743} |
| `desktopPssKb` | {'int': 743} |
| `hostPssKb` | {'int': 743} |
| `kind` | {'str': 743} |
| `memAvailableKb` | {'int': 743} |
| `memTotalKb` | {'int': 743} |
| `otherPssKb` | {'int': 743} |
| `processes` | {'int': 743} |
| `pssFallbackProcesses` | {'int': 743} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
