# sandbox_telemetry_parse — 2026-12-11 00:24:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3950890 lines=8747
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8729 |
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
| `chromeBrowserPssKb` | {'int': 8729} |
| `chromeGpuPssKb` | {'int': 8729} |
| `chromeOtherPssKb` | {'int': 8729} |
| `chromeProcesses` | {'int': 8729} |
| `chromeProfiles` | {'int': 8729} |
| `chromeRendererMaxPssKb` | {'int': 8729} |
| `chromeRendererPssKb` | {'int': 8729} |
| `chromeRenderers` | {'int': 8729} |
| `chromeTabs` | {'int': 8729} |
| `chromeTabsProbedProfiles` | {'int': 8729} |
| `chromeUtilityPssKb` | {'int': 8729} |
| `desktopPssKb` | {'int': 8729} |
| `hostPssKb` | {'int': 8729} |
| `kind` | {'str': 8729} |
| `memAvailableKb` | {'int': 8729} |
| `memTotalKb` | {'int': 8729} |
| `otherPssKb` | {'int': 8729} |
| `processes` | {'int': 8729} |
| `pssFallbackProcesses` | {'int': 8729} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
