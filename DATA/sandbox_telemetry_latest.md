# sandbox_telemetry_parse — 2026-12-08 23:55:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2973477 lines=6584
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6570 |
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
| `chromeBrowserPssKb` | {'int': 6570} |
| `chromeGpuPssKb` | {'int': 6570} |
| `chromeOtherPssKb` | {'int': 6570} |
| `chromeProcesses` | {'int': 6570} |
| `chromeProfiles` | {'int': 6570} |
| `chromeRendererMaxPssKb` | {'int': 6570} |
| `chromeRendererPssKb` | {'int': 6570} |
| `chromeRenderers` | {'int': 6570} |
| `chromeTabs` | {'int': 6570} |
| `chromeTabsProbedProfiles` | {'int': 6570} |
| `chromeUtilityPssKb` | {'int': 6570} |
| `desktopPssKb` | {'int': 6570} |
| `hostPssKb` | {'int': 6570} |
| `kind` | {'str': 6570} |
| `memAvailableKb` | {'int': 6570} |
| `memTotalKb` | {'int': 6570} |
| `otherPssKb` | {'int': 6570} |
| `processes` | {'int': 6570} |
| `pssFallbackProcesses` | {'int': 6570} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
