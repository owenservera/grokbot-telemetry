# sandbox_telemetry_parse — 2026-12-10 20:05:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3861665 lines=8550
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8532 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8532} |
| `chromeGpuPssKb` | {'int': 8532} |
| `chromeOtherPssKb` | {'int': 8532} |
| `chromeProcesses` | {'int': 8532} |
| `chromeProfiles` | {'int': 8532} |
| `chromeRendererMaxPssKb` | {'int': 8532} |
| `chromeRendererPssKb` | {'int': 8532} |
| `chromeRenderers` | {'int': 8532} |
| `chromeTabs` | {'int': 8532} |
| `chromeTabsProbedProfiles` | {'int': 8532} |
| `chromeUtilityPssKb` | {'int': 8532} |
| `desktopPssKb` | {'int': 8532} |
| `hostPssKb` | {'int': 8532} |
| `kind` | {'str': 8532} |
| `memAvailableKb` | {'int': 8532} |
| `memTotalKb` | {'int': 8532} |
| `otherPssKb` | {'int': 8532} |
| `processes` | {'int': 8532} |
| `pssFallbackProcesses` | {'int': 8532} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
