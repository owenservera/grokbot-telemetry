# sandbox_telemetry_parse — 2026-11-29 16:58:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1480217 lines=3278
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3270 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 3270} |
| `chromeGpuPssKb` | {'int': 3270} |
| `chromeOtherPssKb` | {'int': 3270} |
| `chromeProcesses` | {'int': 3270} |
| `chromeProfiles` | {'int': 3270} |
| `chromeRendererMaxPssKb` | {'int': 3270} |
| `chromeRendererPssKb` | {'int': 3270} |
| `chromeRenderers` | {'int': 3270} |
| `chromeTabs` | {'int': 3270} |
| `chromeTabsProbedProfiles` | {'int': 3270} |
| `chromeUtilityPssKb` | {'int': 3270} |
| `desktopPssKb` | {'int': 3270} |
| `hostPssKb` | {'int': 3270} |
| `kind` | {'str': 3270} |
| `memAvailableKb` | {'int': 3270} |
| `memTotalKb` | {'int': 3270} |
| `otherPssKb` | {'int': 3270} |
| `processes` | {'int': 3270} |
| `pssFallbackProcesses` | {'int': 3270} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
