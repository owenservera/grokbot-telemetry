# sandbox_telemetry_parse — 2026-12-10 14:09:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3739236 lines=8278
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8262 |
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
| `chromeBrowserPssKb` | {'int': 8262} |
| `chromeGpuPssKb` | {'int': 8262} |
| `chromeOtherPssKb` | {'int': 8262} |
| `chromeProcesses` | {'int': 8262} |
| `chromeProfiles` | {'int': 8262} |
| `chromeRendererMaxPssKb` | {'int': 8262} |
| `chromeRendererPssKb` | {'int': 8262} |
| `chromeRenderers` | {'int': 8262} |
| `chromeTabs` | {'int': 8262} |
| `chromeTabsProbedProfiles` | {'int': 8262} |
| `chromeUtilityPssKb` | {'int': 8262} |
| `desktopPssKb` | {'int': 8262} |
| `hostPssKb` | {'int': 8262} |
| `kind` | {'str': 8262} |
| `memAvailableKb` | {'int': 8262} |
| `memTotalKb` | {'int': 8262} |
| `otherPssKb` | {'int': 8262} |
| `processes` | {'int': 8262} |
| `pssFallbackProcesses` | {'int': 8262} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
