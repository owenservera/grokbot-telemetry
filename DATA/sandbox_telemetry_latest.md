# sandbox_telemetry_parse — 2026-12-06 15:32:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1824906 lines=4045
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4033 |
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
| `chromeBrowserPssKb` | {'int': 4033} |
| `chromeGpuPssKb` | {'int': 4033} |
| `chromeOtherPssKb` | {'int': 4033} |
| `chromeProcesses` | {'int': 4033} |
| `chromeProfiles` | {'int': 4033} |
| `chromeRendererMaxPssKb` | {'int': 4033} |
| `chromeRendererPssKb` | {'int': 4033} |
| `chromeRenderers` | {'int': 4033} |
| `chromeTabs` | {'int': 4033} |
| `chromeTabsProbedProfiles` | {'int': 4033} |
| `chromeUtilityPssKb` | {'int': 4033} |
| `desktopPssKb` | {'int': 4033} |
| `hostPssKb` | {'int': 4033} |
| `kind` | {'str': 4033} |
| `memAvailableKb` | {'int': 4033} |
| `memTotalKb` | {'int': 4033} |
| `otherPssKb` | {'int': 4033} |
| `processes` | {'int': 4033} |
| `pssFallbackProcesses` | {'int': 4033} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
