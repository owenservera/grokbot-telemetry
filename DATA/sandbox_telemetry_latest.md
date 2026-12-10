# sandbox_telemetry_parse — 2026-12-10 23:22:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3928242 lines=8697
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8679 |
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
| `chromeBrowserPssKb` | {'int': 8679} |
| `chromeGpuPssKb` | {'int': 8679} |
| `chromeOtherPssKb` | {'int': 8679} |
| `chromeProcesses` | {'int': 8679} |
| `chromeProfiles` | {'int': 8679} |
| `chromeRendererMaxPssKb` | {'int': 8679} |
| `chromeRendererPssKb` | {'int': 8679} |
| `chromeRenderers` | {'int': 8679} |
| `chromeTabs` | {'int': 8679} |
| `chromeTabsProbedProfiles` | {'int': 8679} |
| `chromeUtilityPssKb` | {'int': 8679} |
| `desktopPssKb` | {'int': 8679} |
| `hostPssKb` | {'int': 8679} |
| `kind` | {'str': 8679} |
| `memAvailableKb` | {'int': 8679} |
| `memTotalKb` | {'int': 8679} |
| `otherPssKb` | {'int': 8679} |
| `processes` | {'int': 8679} |
| `pssFallbackProcesses` | {'int': 8679} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
