# sandbox_telemetry_parse — 2026-11-29 18:39:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1512824 lines=3350
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3342 |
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
| `chromeBrowserPssKb` | {'int': 3342} |
| `chromeGpuPssKb` | {'int': 3342} |
| `chromeOtherPssKb` | {'int': 3342} |
| `chromeProcesses` | {'int': 3342} |
| `chromeProfiles` | {'int': 3342} |
| `chromeRendererMaxPssKb` | {'int': 3342} |
| `chromeRendererPssKb` | {'int': 3342} |
| `chromeRenderers` | {'int': 3342} |
| `chromeTabs` | {'int': 3342} |
| `chromeTabsProbedProfiles` | {'int': 3342} |
| `chromeUtilityPssKb` | {'int': 3342} |
| `desktopPssKb` | {'int': 3342} |
| `hostPssKb` | {'int': 3342} |
| `kind` | {'str': 3342} |
| `memAvailableKb` | {'int': 3342} |
| `memTotalKb` | {'int': 3342} |
| `otherPssKb` | {'int': 3342} |
| `processes` | {'int': 3342} |
| `pssFallbackProcesses` | {'int': 3342} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
