# sandbox_telemetry_parse — 2026-12-09 23:35:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3437356 lines=7611
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7595 |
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
| `chromeBrowserPssKb` | {'int': 7595} |
| `chromeGpuPssKb` | {'int': 7595} |
| `chromeOtherPssKb` | {'int': 7595} |
| `chromeProcesses` | {'int': 7595} |
| `chromeProfiles` | {'int': 7595} |
| `chromeRendererMaxPssKb` | {'int': 7595} |
| `chromeRendererPssKb` | {'int': 7595} |
| `chromeRenderers` | {'int': 7595} |
| `chromeTabs` | {'int': 7595} |
| `chromeTabsProbedProfiles` | {'int': 7595} |
| `chromeUtilityPssKb` | {'int': 7595} |
| `desktopPssKb` | {'int': 7595} |
| `hostPssKb` | {'int': 7595} |
| `kind` | {'str': 7595} |
| `memAvailableKb` | {'int': 7595} |
| `memTotalKb` | {'int': 7595} |
| `otherPssKb` | {'int': 7595} |
| `processes` | {'int': 7595} |
| `pssFallbackProcesses` | {'int': 7595} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
