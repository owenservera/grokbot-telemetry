# sandbox_telemetry_parse — 2026-12-08 11:26:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2730342 lines=6045
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6033 |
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
| `chromeBrowserPssKb` | {'int': 6033} |
| `chromeGpuPssKb` | {'int': 6033} |
| `chromeOtherPssKb` | {'int': 6033} |
| `chromeProcesses` | {'int': 6033} |
| `chromeProfiles` | {'int': 6033} |
| `chromeRendererMaxPssKb` | {'int': 6033} |
| `chromeRendererPssKb` | {'int': 6033} |
| `chromeRenderers` | {'int': 6033} |
| `chromeTabs` | {'int': 6033} |
| `chromeTabsProbedProfiles` | {'int': 6033} |
| `chromeUtilityPssKb` | {'int': 6033} |
| `desktopPssKb` | {'int': 6033} |
| `hostPssKb` | {'int': 6033} |
| `kind` | {'str': 6033} |
| `memAvailableKb` | {'int': 6033} |
| `memTotalKb` | {'int': 6033} |
| `otherPssKb` | {'int': 6033} |
| `processes` | {'int': 6033} |
| `pssFallbackProcesses` | {'int': 6033} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
