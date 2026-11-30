# sandbox_telemetry_parse — 2026-11-30 15:25:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1915086 lines=4239
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4231 |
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
| `chromeBrowserPssKb` | {'int': 4231} |
| `chromeGpuPssKb` | {'int': 4231} |
| `chromeOtherPssKb` | {'int': 4231} |
| `chromeProcesses` | {'int': 4231} |
| `chromeProfiles` | {'int': 4231} |
| `chromeRendererMaxPssKb` | {'int': 4231} |
| `chromeRendererPssKb` | {'int': 4231} |
| `chromeRenderers` | {'int': 4231} |
| `chromeTabs` | {'int': 4231} |
| `chromeTabsProbedProfiles` | {'int': 4231} |
| `chromeUtilityPssKb` | {'int': 4231} |
| `desktopPssKb` | {'int': 4231} |
| `hostPssKb` | {'int': 4231} |
| `kind` | {'str': 4231} |
| `memAvailableKb` | {'int': 4231} |
| `memTotalKb` | {'int': 4231} |
| `otherPssKb` | {'int': 4231} |
| `processes` | {'int': 4231} |
| `pssFallbackProcesses` | {'int': 4231} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
