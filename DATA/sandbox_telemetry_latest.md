# sandbox_telemetry_parse — 2026-12-10 23:00:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3920996 lines=8681
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8663 |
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
| `chromeBrowserPssKb` | {'int': 8663} |
| `chromeGpuPssKb` | {'int': 8663} |
| `chromeOtherPssKb` | {'int': 8663} |
| `chromeProcesses` | {'int': 8663} |
| `chromeProfiles` | {'int': 8663} |
| `chromeRendererMaxPssKb` | {'int': 8663} |
| `chromeRendererPssKb` | {'int': 8663} |
| `chromeRenderers` | {'int': 8663} |
| `chromeTabs` | {'int': 8663} |
| `chromeTabsProbedProfiles` | {'int': 8663} |
| `chromeUtilityPssKb` | {'int': 8663} |
| `desktopPssKb` | {'int': 8663} |
| `hostPssKb` | {'int': 8663} |
| `kind` | {'str': 8663} |
| `memAvailableKb` | {'int': 8663} |
| `memTotalKb` | {'int': 8663} |
| `otherPssKb` | {'int': 8663} |
| `processes` | {'int': 8663} |
| `pssFallbackProcesses` | {'int': 8663} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
