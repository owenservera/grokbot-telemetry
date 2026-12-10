# sandbox_telemetry_parse — 2026-12-10 17:22:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3805507 lines=8426
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8408 |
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
| `chromeBrowserPssKb` | {'int': 8408} |
| `chromeGpuPssKb` | {'int': 8408} |
| `chromeOtherPssKb` | {'int': 8408} |
| `chromeProcesses` | {'int': 8408} |
| `chromeProfiles` | {'int': 8408} |
| `chromeRendererMaxPssKb` | {'int': 8408} |
| `chromeRendererPssKb` | {'int': 8408} |
| `chromeRenderers` | {'int': 8408} |
| `chromeTabs` | {'int': 8408} |
| `chromeTabsProbedProfiles` | {'int': 8408} |
| `chromeUtilityPssKb` | {'int': 8408} |
| `desktopPssKb` | {'int': 8408} |
| `hostPssKb` | {'int': 8408} |
| `kind` | {'str': 8408} |
| `memAvailableKb` | {'int': 8408} |
| `memTotalKb` | {'int': 8408} |
| `otherPssKb` | {'int': 8408} |
| `processes` | {'int': 8408} |
| `pssFallbackProcesses` | {'int': 8408} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
