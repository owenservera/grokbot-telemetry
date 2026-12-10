# sandbox_telemetry_parse — 2026-12-10 18:33:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3829962 lines=8480
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8462 |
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
| `chromeBrowserPssKb` | {'int': 8462} |
| `chromeGpuPssKb` | {'int': 8462} |
| `chromeOtherPssKb` | {'int': 8462} |
| `chromeProcesses` | {'int': 8462} |
| `chromeProfiles` | {'int': 8462} |
| `chromeRendererMaxPssKb` | {'int': 8462} |
| `chromeRendererPssKb` | {'int': 8462} |
| `chromeRenderers` | {'int': 8462} |
| `chromeTabs` | {'int': 8462} |
| `chromeTabsProbedProfiles` | {'int': 8462} |
| `chromeUtilityPssKb` | {'int': 8462} |
| `desktopPssKb` | {'int': 8462} |
| `hostPssKb` | {'int': 8462} |
| `kind` | {'str': 8462} |
| `memAvailableKb` | {'int': 8462} |
| `memTotalKb` | {'int': 8462} |
| `otherPssKb` | {'int': 8462} |
| `processes` | {'int': 8462} |
| `pssFallbackProcesses` | {'int': 8462} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
