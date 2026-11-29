# sandbox_telemetry_parse — 2026-11-29 01:29:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1149445 lines=2547
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2539 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2539} |
| `chromeGpuPssKb` | {'int': 2539} |
| `chromeOtherPssKb` | {'int': 2539} |
| `chromeProcesses` | {'int': 2539} |
| `chromeProfiles` | {'int': 2539} |
| `chromeRendererMaxPssKb` | {'int': 2539} |
| `chromeRendererPssKb` | {'int': 2539} |
| `chromeRenderers` | {'int': 2539} |
| `chromeTabs` | {'int': 2539} |
| `chromeTabsProbedProfiles` | {'int': 2539} |
| `chromeUtilityPssKb` | {'int': 2539} |
| `desktopPssKb` | {'int': 2539} |
| `hostPssKb` | {'int': 2539} |
| `kind` | {'str': 2539} |
| `memAvailableKb` | {'int': 2539} |
| `memTotalKb` | {'int': 2539} |
| `otherPssKb` | {'int': 2539} |
| `processes` | {'int': 2539} |
| `pssFallbackProcesses` | {'int': 2539} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
