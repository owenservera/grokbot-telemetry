# sandbox_telemetry_parse — 2026-12-10 18:46:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3832679 lines=8486
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8468 |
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
| `chromeBrowserPssKb` | {'int': 8468} |
| `chromeGpuPssKb` | {'int': 8468} |
| `chromeOtherPssKb` | {'int': 8468} |
| `chromeProcesses` | {'int': 8468} |
| `chromeProfiles` | {'int': 8468} |
| `chromeRendererMaxPssKb` | {'int': 8468} |
| `chromeRendererPssKb` | {'int': 8468} |
| `chromeRenderers` | {'int': 8468} |
| `chromeTabs` | {'int': 8468} |
| `chromeTabsProbedProfiles` | {'int': 8468} |
| `chromeUtilityPssKb` | {'int': 8468} |
| `desktopPssKb` | {'int': 8468} |
| `hostPssKb` | {'int': 8468} |
| `kind` | {'str': 8468} |
| `memAvailableKb` | {'int': 8468} |
| `memTotalKb` | {'int': 8468} |
| `otherPssKb` | {'int': 8468} |
| `processes` | {'int': 8468} |
| `pssFallbackProcesses` | {'int': 8468} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
