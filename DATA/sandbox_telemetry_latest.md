# sandbox_telemetry_parse — 2026-12-02 01:32:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2554697 lines=5655
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5645 |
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
| `chromeBrowserPssKb` | {'int': 5645} |
| `chromeGpuPssKb` | {'int': 5645} |
| `chromeOtherPssKb` | {'int': 5645} |
| `chromeProcesses` | {'int': 5645} |
| `chromeProfiles` | {'int': 5645} |
| `chromeRendererMaxPssKb` | {'int': 5645} |
| `chromeRendererPssKb` | {'int': 5645} |
| `chromeRenderers` | {'int': 5645} |
| `chromeTabs` | {'int': 5645} |
| `chromeTabsProbedProfiles` | {'int': 5645} |
| `chromeUtilityPssKb` | {'int': 5645} |
| `desktopPssKb` | {'int': 5645} |
| `hostPssKb` | {'int': 5645} |
| `kind` | {'str': 5645} |
| `memAvailableKb` | {'int': 5645} |
| `memTotalKb` | {'int': 5645} |
| `otherPssKb` | {'int': 5645} |
| `processes` | {'int': 5645} |
| `pssFallbackProcesses` | {'int': 5645} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
