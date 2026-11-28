# sandbox_telemetry_parse — 2026-11-29 00:03:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1119135 lines=2480
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2472 |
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
| `chromeBrowserPssKb` | {'int': 2472} |
| `chromeGpuPssKb` | {'int': 2472} |
| `chromeOtherPssKb` | {'int': 2472} |
| `chromeProcesses` | {'int': 2472} |
| `chromeProfiles` | {'int': 2472} |
| `chromeRendererMaxPssKb` | {'int': 2472} |
| `chromeRendererPssKb` | {'int': 2472} |
| `chromeRenderers` | {'int': 2472} |
| `chromeTabs` | {'int': 2472} |
| `chromeTabsProbedProfiles` | {'int': 2472} |
| `chromeUtilityPssKb` | {'int': 2472} |
| `desktopPssKb` | {'int': 2472} |
| `hostPssKb` | {'int': 2472} |
| `kind` | {'str': 2472} |
| `memAvailableKb` | {'int': 2472} |
| `memTotalKb` | {'int': 2472} |
| `otherPssKb` | {'int': 2472} |
| `processes` | {'int': 2472} |
| `pssFallbackProcesses` | {'int': 2472} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
