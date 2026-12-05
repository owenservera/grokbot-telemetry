# sandbox_telemetry_parse — 2026-12-05 17:49:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1415579 lines=3140
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3128 |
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
| `chromeBrowserPssKb` | {'int': 3128} |
| `chromeGpuPssKb` | {'int': 3128} |
| `chromeOtherPssKb` | {'int': 3128} |
| `chromeProcesses` | {'int': 3128} |
| `chromeProfiles` | {'int': 3128} |
| `chromeRendererMaxPssKb` | {'int': 3128} |
| `chromeRendererPssKb` | {'int': 3128} |
| `chromeRenderers` | {'int': 3128} |
| `chromeTabs` | {'int': 3128} |
| `chromeTabsProbedProfiles` | {'int': 3128} |
| `chromeUtilityPssKb` | {'int': 3128} |
| `desktopPssKb` | {'int': 3128} |
| `hostPssKb` | {'int': 3128} |
| `kind` | {'str': 3128} |
| `memAvailableKb` | {'int': 3128} |
| `memTotalKb` | {'int': 3128} |
| `otherPssKb` | {'int': 3128} |
| `processes` | {'int': 3128} |
| `pssFallbackProcesses` | {'int': 3128} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
