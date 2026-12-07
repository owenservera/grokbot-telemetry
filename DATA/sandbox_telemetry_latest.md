# sandbox_telemetry_parse — 2026-12-07 05:12:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2094675 lines=4641
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4629 |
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
| `chromeBrowserPssKb` | {'int': 4629} |
| `chromeGpuPssKb` | {'int': 4629} |
| `chromeOtherPssKb` | {'int': 4629} |
| `chromeProcesses` | {'int': 4629} |
| `chromeProfiles` | {'int': 4629} |
| `chromeRendererMaxPssKb` | {'int': 4629} |
| `chromeRendererPssKb` | {'int': 4629} |
| `chromeRenderers` | {'int': 4629} |
| `chromeTabs` | {'int': 4629} |
| `chromeTabsProbedProfiles` | {'int': 4629} |
| `chromeUtilityPssKb` | {'int': 4629} |
| `desktopPssKb` | {'int': 4629} |
| `hostPssKb` | {'int': 4629} |
| `kind` | {'str': 4629} |
| `memAvailableKb` | {'int': 4629} |
| `memTotalKb` | {'int': 4629} |
| `otherPssKb` | {'int': 4629} |
| `processes` | {'int': 4629} |
| `pssFallbackProcesses` | {'int': 4629} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
