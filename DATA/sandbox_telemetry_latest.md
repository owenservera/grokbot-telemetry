# sandbox_telemetry_parse — 2026-12-01 17:03:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2399129 lines=5311
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5301 |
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
| `chromeBrowserPssKb` | {'int': 5301} |
| `chromeGpuPssKb` | {'int': 5301} |
| `chromeOtherPssKb` | {'int': 5301} |
| `chromeProcesses` | {'int': 5301} |
| `chromeProfiles` | {'int': 5301} |
| `chromeRendererMaxPssKb` | {'int': 5301} |
| `chromeRendererPssKb` | {'int': 5301} |
| `chromeRenderers` | {'int': 5301} |
| `chromeTabs` | {'int': 5301} |
| `chromeTabsProbedProfiles` | {'int': 5301} |
| `chromeUtilityPssKb` | {'int': 5301} |
| `desktopPssKb` | {'int': 5301} |
| `hostPssKb` | {'int': 5301} |
| `kind` | {'str': 5301} |
| `memAvailableKb` | {'int': 5301} |
| `memTotalKb` | {'int': 5301} |
| `otherPssKb` | {'int': 5301} |
| `processes` | {'int': 5301} |
| `pssFallbackProcesses` | {'int': 5301} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
