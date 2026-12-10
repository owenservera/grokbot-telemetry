# sandbox_telemetry_parse — 2026-12-10 03:03:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3508813 lines=7769
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7753 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7753} |
| `chromeGpuPssKb` | {'int': 7753} |
| `chromeOtherPssKb` | {'int': 7753} |
| `chromeProcesses` | {'int': 7753} |
| `chromeProfiles` | {'int': 7753} |
| `chromeRendererMaxPssKb` | {'int': 7753} |
| `chromeRendererPssKb` | {'int': 7753} |
| `chromeRenderers` | {'int': 7753} |
| `chromeTabs` | {'int': 7753} |
| `chromeTabsProbedProfiles` | {'int': 7753} |
| `chromeUtilityPssKb` | {'int': 7753} |
| `desktopPssKb` | {'int': 7753} |
| `hostPssKb` | {'int': 7753} |
| `kind` | {'str': 7753} |
| `memAvailableKb` | {'int': 7753} |
| `memTotalKb` | {'int': 7753} |
| `otherPssKb` | {'int': 7753} |
| `processes` | {'int': 7753} |
| `pssFallbackProcesses` | {'int': 7753} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
