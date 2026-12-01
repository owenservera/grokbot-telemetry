# sandbox_telemetry_parse — 2026-12-01 04:11:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2162017 lines=4785
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4777 |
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
| `chromeBrowserPssKb` | {'int': 4777} |
| `chromeGpuPssKb` | {'int': 4777} |
| `chromeOtherPssKb` | {'int': 4777} |
| `chromeProcesses` | {'int': 4777} |
| `chromeProfiles` | {'int': 4777} |
| `chromeRendererMaxPssKb` | {'int': 4777} |
| `chromeRendererPssKb` | {'int': 4777} |
| `chromeRenderers` | {'int': 4777} |
| `chromeTabs` | {'int': 4777} |
| `chromeTabsProbedProfiles` | {'int': 4777} |
| `chromeUtilityPssKb` | {'int': 4777} |
| `desktopPssKb` | {'int': 4777} |
| `hostPssKb` | {'int': 4777} |
| `kind` | {'str': 4777} |
| `memAvailableKb` | {'int': 4777} |
| `memTotalKb` | {'int': 4777} |
| `otherPssKb` | {'int': 4777} |
| `processes` | {'int': 4777} |
| `pssFallbackProcesses` | {'int': 4777} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
