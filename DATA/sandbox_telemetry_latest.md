# sandbox_telemetry_parse — 2026-12-09 22:14:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3412022 lines=7555
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7539 |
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
| `chromeBrowserPssKb` | {'int': 7539} |
| `chromeGpuPssKb` | {'int': 7539} |
| `chromeOtherPssKb` | {'int': 7539} |
| `chromeProcesses` | {'int': 7539} |
| `chromeProfiles` | {'int': 7539} |
| `chromeRendererMaxPssKb` | {'int': 7539} |
| `chromeRendererPssKb` | {'int': 7539} |
| `chromeRenderers` | {'int': 7539} |
| `chromeTabs` | {'int': 7539} |
| `chromeTabsProbedProfiles` | {'int': 7539} |
| `chromeUtilityPssKb` | {'int': 7539} |
| `desktopPssKb` | {'int': 7539} |
| `hostPssKb` | {'int': 7539} |
| `kind` | {'str': 7539} |
| `memAvailableKb` | {'int': 7539} |
| `memTotalKb` | {'int': 7539} |
| `otherPssKb` | {'int': 7539} |
| `processes` | {'int': 7539} |
| `pssFallbackProcesses` | {'int': 7539} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
