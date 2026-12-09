# sandbox_telemetry_parse — 2026-12-09 04:48:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3068417 lines=6794
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6780 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6780} |
| `chromeGpuPssKb` | {'int': 6780} |
| `chromeOtherPssKb` | {'int': 6780} |
| `chromeProcesses` | {'int': 6780} |
| `chromeProfiles` | {'int': 6780} |
| `chromeRendererMaxPssKb` | {'int': 6780} |
| `chromeRendererPssKb` | {'int': 6780} |
| `chromeRenderers` | {'int': 6780} |
| `chromeTabs` | {'int': 6780} |
| `chromeTabsProbedProfiles` | {'int': 6780} |
| `chromeUtilityPssKb` | {'int': 6780} |
| `desktopPssKb` | {'int': 6780} |
| `hostPssKb` | {'int': 6780} |
| `kind` | {'str': 6780} |
| `memAvailableKb` | {'int': 6780} |
| `memTotalKb` | {'int': 6780} |
| `otherPssKb` | {'int': 6780} |
| `processes` | {'int': 6780} |
| `pssFallbackProcesses` | {'int': 6780} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
