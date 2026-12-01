# sandbox_telemetry_parse — 2026-12-01 20:08:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2452944 lines=5430
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5420 |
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
| `chromeBrowserPssKb` | {'int': 5420} |
| `chromeGpuPssKb` | {'int': 5420} |
| `chromeOtherPssKb` | {'int': 5420} |
| `chromeProcesses` | {'int': 5420} |
| `chromeProfiles` | {'int': 5420} |
| `chromeRendererMaxPssKb` | {'int': 5420} |
| `chromeRendererPssKb` | {'int': 5420} |
| `chromeRenderers` | {'int': 5420} |
| `chromeTabs` | {'int': 5420} |
| `chromeTabsProbedProfiles` | {'int': 5420} |
| `chromeUtilityPssKb` | {'int': 5420} |
| `desktopPssKb` | {'int': 5420} |
| `hostPssKb` | {'int': 5420} |
| `kind` | {'str': 5420} |
| `memAvailableKb` | {'int': 5420} |
| `memTotalKb` | {'int': 5420} |
| `otherPssKb` | {'int': 5420} |
| `processes` | {'int': 5420} |
| `pssFallbackProcesses` | {'int': 5420} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
