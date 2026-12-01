# sandbox_telemetry_parse — 2026-12-01 10:03:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2264654 lines=5012
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5004 |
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
| `chromeBrowserPssKb` | {'int': 5004} |
| `chromeGpuPssKb` | {'int': 5004} |
| `chromeOtherPssKb` | {'int': 5004} |
| `chromeProcesses` | {'int': 5004} |
| `chromeProfiles` | {'int': 5004} |
| `chromeRendererMaxPssKb` | {'int': 5004} |
| `chromeRendererPssKb` | {'int': 5004} |
| `chromeRenderers` | {'int': 5004} |
| `chromeTabs` | {'int': 5004} |
| `chromeTabsProbedProfiles` | {'int': 5004} |
| `chromeUtilityPssKb` | {'int': 5004} |
| `desktopPssKb` | {'int': 5004} |
| `hostPssKb` | {'int': 5004} |
| `kind` | {'str': 5004} |
| `memAvailableKb` | {'int': 5004} |
| `memTotalKb` | {'int': 5004} |
| `otherPssKb` | {'int': 5004} |
| `processes` | {'int': 5004} |
| `pssFallbackProcesses` | {'int': 5004} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
