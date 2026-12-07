# sandbox_telemetry_parse — 2026-12-07 06:45:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2127717 lines=4714
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4702 |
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
| `chromeBrowserPssKb` | {'int': 4702} |
| `chromeGpuPssKb` | {'int': 4702} |
| `chromeOtherPssKb` | {'int': 4702} |
| `chromeProcesses` | {'int': 4702} |
| `chromeProfiles` | {'int': 4702} |
| `chromeRendererMaxPssKb` | {'int': 4702} |
| `chromeRendererPssKb` | {'int': 4702} |
| `chromeRenderers` | {'int': 4702} |
| `chromeTabs` | {'int': 4702} |
| `chromeTabsProbedProfiles` | {'int': 4702} |
| `chromeUtilityPssKb` | {'int': 4702} |
| `desktopPssKb` | {'int': 4702} |
| `hostPssKb` | {'int': 4702} |
| `kind` | {'str': 4702} |
| `memAvailableKb` | {'int': 4702} |
| `memTotalKb` | {'int': 4702} |
| `otherPssKb` | {'int': 4702} |
| `processes` | {'int': 4702} |
| `pssFallbackProcesses` | {'int': 4702} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
