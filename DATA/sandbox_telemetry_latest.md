# sandbox_telemetry_parse — 2026-12-06 04:32:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1621814 lines=3596
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3584 |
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
| `chromeBrowserPssKb` | {'int': 3584} |
| `chromeGpuPssKb` | {'int': 3584} |
| `chromeOtherPssKb` | {'int': 3584} |
| `chromeProcesses` | {'int': 3584} |
| `chromeProfiles` | {'int': 3584} |
| `chromeRendererMaxPssKb` | {'int': 3584} |
| `chromeRendererPssKb` | {'int': 3584} |
| `chromeRenderers` | {'int': 3584} |
| `chromeTabs` | {'int': 3584} |
| `chromeTabsProbedProfiles` | {'int': 3584} |
| `chromeUtilityPssKb` | {'int': 3584} |
| `desktopPssKb` | {'int': 3584} |
| `hostPssKb` | {'int': 3584} |
| `kind` | {'str': 3584} |
| `memAvailableKb` | {'int': 3584} |
| `memTotalKb` | {'int': 3584} |
| `otherPssKb` | {'int': 3584} |
| `processes` | {'int': 3584} |
| `pssFallbackProcesses` | {'int': 3584} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
