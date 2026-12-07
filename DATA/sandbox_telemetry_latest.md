# sandbox_telemetry_parse — 2026-12-07 07:07:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2134965 lines=4730
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4718 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 4718} |
| `chromeGpuPssKb` | {'int': 4718} |
| `chromeOtherPssKb` | {'int': 4718} |
| `chromeProcesses` | {'int': 4718} |
| `chromeProfiles` | {'int': 4718} |
| `chromeRendererMaxPssKb` | {'int': 4718} |
| `chromeRendererPssKb` | {'int': 4718} |
| `chromeRenderers` | {'int': 4718} |
| `chromeTabs` | {'int': 4718} |
| `chromeTabsProbedProfiles` | {'int': 4718} |
| `chromeUtilityPssKb` | {'int': 4718} |
| `desktopPssKb` | {'int': 4718} |
| `hostPssKb` | {'int': 4718} |
| `kind` | {'str': 4718} |
| `memAvailableKb` | {'int': 4718} |
| `memTotalKb` | {'int': 4718} |
| `otherPssKb` | {'int': 4718} |
| `processes` | {'int': 4718} |
| `pssFallbackProcesses` | {'int': 4718} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
