# sandbox_telemetry_parse — 2026-11-29 03:13:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1189289 lines=2635
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2627 |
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
| `chromeBrowserPssKb` | {'int': 2627} |
| `chromeGpuPssKb` | {'int': 2627} |
| `chromeOtherPssKb` | {'int': 2627} |
| `chromeProcesses` | {'int': 2627} |
| `chromeProfiles` | {'int': 2627} |
| `chromeRendererMaxPssKb` | {'int': 2627} |
| `chromeRendererPssKb` | {'int': 2627} |
| `chromeRenderers` | {'int': 2627} |
| `chromeTabs` | {'int': 2627} |
| `chromeTabsProbedProfiles` | {'int': 2627} |
| `chromeUtilityPssKb` | {'int': 2627} |
| `desktopPssKb` | {'int': 2627} |
| `hostPssKb` | {'int': 2627} |
| `kind` | {'str': 2627} |
| `memAvailableKb` | {'int': 2627} |
| `memTotalKb` | {'int': 2627} |
| `otherPssKb` | {'int': 2627} |
| `processes` | {'int': 2627} |
| `pssFallbackProcesses` | {'int': 2627} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
