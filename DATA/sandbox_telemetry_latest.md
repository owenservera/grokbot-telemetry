# sandbox_telemetry_parse — 2026-12-01 04:14:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2163373 lines=4788
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4780 |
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
| `chromeBrowserPssKb` | {'int': 4780} |
| `chromeGpuPssKb` | {'int': 4780} |
| `chromeOtherPssKb` | {'int': 4780} |
| `chromeProcesses` | {'int': 4780} |
| `chromeProfiles` | {'int': 4780} |
| `chromeRendererMaxPssKb` | {'int': 4780} |
| `chromeRendererPssKb` | {'int': 4780} |
| `chromeRenderers` | {'int': 4780} |
| `chromeTabs` | {'int': 4780} |
| `chromeTabsProbedProfiles` | {'int': 4780} |
| `chromeUtilityPssKb` | {'int': 4780} |
| `desktopPssKb` | {'int': 4780} |
| `hostPssKb` | {'int': 4780} |
| `kind` | {'str': 4780} |
| `memAvailableKb` | {'int': 4780} |
| `memTotalKb` | {'int': 4780} |
| `otherPssKb` | {'int': 4780} |
| `processes` | {'int': 4780} |
| `pssFallbackProcesses` | {'int': 4780} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
