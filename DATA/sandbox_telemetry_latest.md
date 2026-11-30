# sandbox_telemetry_parse — 2026-11-30 11:11:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1828605 lines=4048
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4040 |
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
| `chromeBrowserPssKb` | {'int': 4040} |
| `chromeGpuPssKb` | {'int': 4040} |
| `chromeOtherPssKb` | {'int': 4040} |
| `chromeProcesses` | {'int': 4040} |
| `chromeProfiles` | {'int': 4040} |
| `chromeRendererMaxPssKb` | {'int': 4040} |
| `chromeRendererPssKb` | {'int': 4040} |
| `chromeRenderers` | {'int': 4040} |
| `chromeTabs` | {'int': 4040} |
| `chromeTabsProbedProfiles` | {'int': 4040} |
| `chromeUtilityPssKb` | {'int': 4040} |
| `desktopPssKb` | {'int': 4040} |
| `hostPssKb` | {'int': 4040} |
| `kind` | {'str': 4040} |
| `memAvailableKb` | {'int': 4040} |
| `memTotalKb` | {'int': 4040} |
| `otherPssKb` | {'int': 4040} |
| `processes` | {'int': 4040} |
| `pssFallbackProcesses` | {'int': 4040} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
