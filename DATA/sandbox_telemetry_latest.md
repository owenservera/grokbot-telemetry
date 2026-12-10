# sandbox_telemetry_parse — 2026-12-10 11:41:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3691681 lines=8173
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8157 |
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
| `chromeBrowserPssKb` | {'int': 8157} |
| `chromeGpuPssKb` | {'int': 8157} |
| `chromeOtherPssKb` | {'int': 8157} |
| `chromeProcesses` | {'int': 8157} |
| `chromeProfiles` | {'int': 8157} |
| `chromeRendererMaxPssKb` | {'int': 8157} |
| `chromeRendererPssKb` | {'int': 8157} |
| `chromeRenderers` | {'int': 8157} |
| `chromeTabs` | {'int': 8157} |
| `chromeTabsProbedProfiles` | {'int': 8157} |
| `chromeUtilityPssKb` | {'int': 8157} |
| `desktopPssKb` | {'int': 8157} |
| `hostPssKb` | {'int': 8157} |
| `kind` | {'str': 8157} |
| `memAvailableKb` | {'int': 8157} |
| `memTotalKb` | {'int': 8157} |
| `otherPssKb` | {'int': 8157} |
| `processes` | {'int': 8157} |
| `pssFallbackProcesses` | {'int': 8157} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
