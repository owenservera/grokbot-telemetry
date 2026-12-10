# sandbox_telemetry_parse — 2026-12-10 20:14:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3864835 lines=8557
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8539 |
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
| `chromeBrowserPssKb` | {'int': 8539} |
| `chromeGpuPssKb` | {'int': 8539} |
| `chromeOtherPssKb` | {'int': 8539} |
| `chromeProcesses` | {'int': 8539} |
| `chromeProfiles` | {'int': 8539} |
| `chromeRendererMaxPssKb` | {'int': 8539} |
| `chromeRendererPssKb` | {'int': 8539} |
| `chromeRenderers` | {'int': 8539} |
| `chromeTabs` | {'int': 8539} |
| `chromeTabsProbedProfiles` | {'int': 8539} |
| `chromeUtilityPssKb` | {'int': 8539} |
| `desktopPssKb` | {'int': 8539} |
| `hostPssKb` | {'int': 8539} |
| `kind` | {'str': 8539} |
| `memAvailableKb` | {'int': 8539} |
| `memTotalKb` | {'int': 8539} |
| `otherPssKb` | {'int': 8539} |
| `processes` | {'int': 8539} |
| `pssFallbackProcesses` | {'int': 8539} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
