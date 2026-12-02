# sandbox_telemetry_parse — 2026-12-02 01:59:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2562381 lines=5672
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5662 |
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
| `chromeBrowserPssKb` | {'int': 5662} |
| `chromeGpuPssKb` | {'int': 5662} |
| `chromeOtherPssKb` | {'int': 5662} |
| `chromeProcesses` | {'int': 5662} |
| `chromeProfiles` | {'int': 5662} |
| `chromeRendererMaxPssKb` | {'int': 5662} |
| `chromeRendererPssKb` | {'int': 5662} |
| `chromeRenderers` | {'int': 5662} |
| `chromeTabs` | {'int': 5662} |
| `chromeTabsProbedProfiles` | {'int': 5662} |
| `chromeUtilityPssKb` | {'int': 5662} |
| `desktopPssKb` | {'int': 5662} |
| `hostPssKb` | {'int': 5662} |
| `kind` | {'str': 5662} |
| `memAvailableKb` | {'int': 5662} |
| `memTotalKb` | {'int': 5662} |
| `otherPssKb` | {'int': 5662} |
| `processes` | {'int': 5662} |
| `pssFallbackProcesses` | {'int': 5662} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
