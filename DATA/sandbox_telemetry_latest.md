# sandbox_telemetry_parse — 2026-12-10 12:16:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3703003 lines=8198
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8182 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 8182} |
| `chromeGpuPssKb` | {'int': 8182} |
| `chromeOtherPssKb` | {'int': 8182} |
| `chromeProcesses` | {'int': 8182} |
| `chromeProfiles` | {'int': 8182} |
| `chromeRendererMaxPssKb` | {'int': 8182} |
| `chromeRendererPssKb` | {'int': 8182} |
| `chromeRenderers` | {'int': 8182} |
| `chromeTabs` | {'int': 8182} |
| `chromeTabsProbedProfiles` | {'int': 8182} |
| `chromeUtilityPssKb` | {'int': 8182} |
| `desktopPssKb` | {'int': 8182} |
| `hostPssKb` | {'int': 8182} |
| `kind` | {'str': 8182} |
| `memAvailableKb` | {'int': 8182} |
| `memTotalKb` | {'int': 8182} |
| `otherPssKb` | {'int': 8182} |
| `processes` | {'int': 8182} |
| `pssFallbackProcesses` | {'int': 8182} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
