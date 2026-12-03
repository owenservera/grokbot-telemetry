# sandbox_telemetry_parse — 2026-12-03 01:32:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=207065 lines=466
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 456 |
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
| `chromeBrowserPssKb` | {'int': 456} |
| `chromeGpuPssKb` | {'int': 456} |
| `chromeOtherPssKb` | {'int': 456} |
| `chromeProcesses` | {'int': 456} |
| `chromeProfiles` | {'int': 456} |
| `chromeRendererMaxPssKb` | {'int': 456} |
| `chromeRendererPssKb` | {'int': 456} |
| `chromeRenderers` | {'int': 456} |
| `chromeTabs` | {'int': 456} |
| `chromeTabsProbedProfiles` | {'int': 456} |
| `chromeUtilityPssKb` | {'int': 456} |
| `desktopPssKb` | {'int': 456} |
| `hostPssKb` | {'int': 456} |
| `kind` | {'str': 456} |
| `memAvailableKb` | {'int': 456} |
| `memTotalKb` | {'int': 456} |
| `otherPssKb` | {'int': 456} |
| `processes` | {'int': 456} |
| `pssFallbackProcesses` | {'int': 456} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
