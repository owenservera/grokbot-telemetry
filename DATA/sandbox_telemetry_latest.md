# sandbox_telemetry_parse — 2026-11-30 15:50:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1925030 lines=4261
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4253 |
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
| `chromeBrowserPssKb` | {'int': 4253} |
| `chromeGpuPssKb` | {'int': 4253} |
| `chromeOtherPssKb` | {'int': 4253} |
| `chromeProcesses` | {'int': 4253} |
| `chromeProfiles` | {'int': 4253} |
| `chromeRendererMaxPssKb` | {'int': 4253} |
| `chromeRendererPssKb` | {'int': 4253} |
| `chromeRenderers` | {'int': 4253} |
| `chromeTabs` | {'int': 4253} |
| `chromeTabsProbedProfiles` | {'int': 4253} |
| `chromeUtilityPssKb` | {'int': 4253} |
| `desktopPssKb` | {'int': 4253} |
| `hostPssKb` | {'int': 4253} |
| `kind` | {'str': 4253} |
| `memAvailableKb` | {'int': 4253} |
| `memTotalKb` | {'int': 4253} |
| `otherPssKb` | {'int': 4253} |
| `processes` | {'int': 4253} |
| `pssFallbackProcesses` | {'int': 4253} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
