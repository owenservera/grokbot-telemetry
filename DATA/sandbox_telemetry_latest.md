# sandbox_telemetry_parse — 2026-12-07 20:13:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2409428 lines=5336
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5324 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 5324} |
| `chromeGpuPssKb` | {'int': 5324} |
| `chromeOtherPssKb` | {'int': 5324} |
| `chromeProcesses` | {'int': 5324} |
| `chromeProfiles` | {'int': 5324} |
| `chromeRendererMaxPssKb` | {'int': 5324} |
| `chromeRendererPssKb` | {'int': 5324} |
| `chromeRenderers` | {'int': 5324} |
| `chromeTabs` | {'int': 5324} |
| `chromeTabsProbedProfiles` | {'int': 5324} |
| `chromeUtilityPssKb` | {'int': 5324} |
| `desktopPssKb` | {'int': 5324} |
| `hostPssKb` | {'int': 5324} |
| `kind` | {'str': 5324} |
| `memAvailableKb` | {'int': 5324} |
| `memTotalKb` | {'int': 5324} |
| `otherPssKb` | {'int': 5324} |
| `processes` | {'int': 5324} |
| `pssFallbackProcesses` | {'int': 5324} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
