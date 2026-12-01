# sandbox_telemetry_parse — 2026-12-01 17:24:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2406830 lines=5328
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5318 |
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
| `chromeBrowserPssKb` | {'int': 5318} |
| `chromeGpuPssKb` | {'int': 5318} |
| `chromeOtherPssKb` | {'int': 5318} |
| `chromeProcesses` | {'int': 5318} |
| `chromeProfiles` | {'int': 5318} |
| `chromeRendererMaxPssKb` | {'int': 5318} |
| `chromeRendererPssKb` | {'int': 5318} |
| `chromeRenderers` | {'int': 5318} |
| `chromeTabs` | {'int': 5318} |
| `chromeTabsProbedProfiles` | {'int': 5318} |
| `chromeUtilityPssKb` | {'int': 5318} |
| `desktopPssKb` | {'int': 5318} |
| `hostPssKb` | {'int': 5318} |
| `kind` | {'str': 5318} |
| `memAvailableKb` | {'int': 5318} |
| `memTotalKb` | {'int': 5318} |
| `otherPssKb` | {'int': 5318} |
| `processes` | {'int': 5318} |
| `pssFallbackProcesses` | {'int': 5318} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
