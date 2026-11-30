# sandbox_telemetry_parse — 2026-11-30 09:48:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1803283 lines=3992
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3984 |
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
| `chromeBrowserPssKb` | {'int': 3984} |
| `chromeGpuPssKb` | {'int': 3984} |
| `chromeOtherPssKb` | {'int': 3984} |
| `chromeProcesses` | {'int': 3984} |
| `chromeProfiles` | {'int': 3984} |
| `chromeRendererMaxPssKb` | {'int': 3984} |
| `chromeRendererPssKb` | {'int': 3984} |
| `chromeRenderers` | {'int': 3984} |
| `chromeTabs` | {'int': 3984} |
| `chromeTabsProbedProfiles` | {'int': 3984} |
| `chromeUtilityPssKb` | {'int': 3984} |
| `desktopPssKb` | {'int': 3984} |
| `hostPssKb` | {'int': 3984} |
| `kind` | {'str': 3984} |
| `memAvailableKb` | {'int': 3984} |
| `memTotalKb` | {'int': 3984} |
| `otherPssKb` | {'int': 3984} |
| `processes` | {'int': 3984} |
| `pssFallbackProcesses` | {'int': 3984} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
