# sandbox_telemetry_parse — 2026-12-05 12:26:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1318795 lines=2926
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2914 |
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
| `chromeBrowserPssKb` | {'int': 2914} |
| `chromeGpuPssKb` | {'int': 2914} |
| `chromeOtherPssKb` | {'int': 2914} |
| `chromeProcesses` | {'int': 2914} |
| `chromeProfiles` | {'int': 2914} |
| `chromeRendererMaxPssKb` | {'int': 2914} |
| `chromeRendererPssKb` | {'int': 2914} |
| `chromeRenderers` | {'int': 2914} |
| `chromeTabs` | {'int': 2914} |
| `chromeTabsProbedProfiles` | {'int': 2914} |
| `chromeUtilityPssKb` | {'int': 2914} |
| `desktopPssKb` | {'int': 2914} |
| `hostPssKb` | {'int': 2914} |
| `kind` | {'str': 2914} |
| `memAvailableKb` | {'int': 2914} |
| `memTotalKb` | {'int': 2914} |
| `otherPssKb` | {'int': 2914} |
| `processes` | {'int': 2914} |
| `pssFallbackProcesses` | {'int': 2914} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
