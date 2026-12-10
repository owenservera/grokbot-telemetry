# sandbox_telemetry_parse — 2026-12-10 22:54:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3917825 lines=8674
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8656 |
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
| `chromeBrowserPssKb` | {'int': 8656} |
| `chromeGpuPssKb` | {'int': 8656} |
| `chromeOtherPssKb` | {'int': 8656} |
| `chromeProcesses` | {'int': 8656} |
| `chromeProfiles` | {'int': 8656} |
| `chromeRendererMaxPssKb` | {'int': 8656} |
| `chromeRendererPssKb` | {'int': 8656} |
| `chromeRenderers` | {'int': 8656} |
| `chromeTabs` | {'int': 8656} |
| `chromeTabsProbedProfiles` | {'int': 8656} |
| `chromeUtilityPssKb` | {'int': 8656} |
| `desktopPssKb` | {'int': 8656} |
| `hostPssKb` | {'int': 8656} |
| `kind` | {'str': 8656} |
| `memAvailableKb` | {'int': 8656} |
| `memTotalKb` | {'int': 8656} |
| `otherPssKb` | {'int': 8656} |
| `processes` | {'int': 8656} |
| `pssFallbackProcesses` | {'int': 8656} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
