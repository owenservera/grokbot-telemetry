# sandbox_telemetry_parse — 2026-12-06 09:56:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1716777 lines=3806
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3794 |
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
| `chromeBrowserPssKb` | {'int': 3794} |
| `chromeGpuPssKb` | {'int': 3794} |
| `chromeOtherPssKb` | {'int': 3794} |
| `chromeProcesses` | {'int': 3794} |
| `chromeProfiles` | {'int': 3794} |
| `chromeRendererMaxPssKb` | {'int': 3794} |
| `chromeRendererPssKb` | {'int': 3794} |
| `chromeRenderers` | {'int': 3794} |
| `chromeTabs` | {'int': 3794} |
| `chromeTabsProbedProfiles` | {'int': 3794} |
| `chromeUtilityPssKb` | {'int': 3794} |
| `desktopPssKb` | {'int': 3794} |
| `hostPssKb` | {'int': 3794} |
| `kind` | {'str': 3794} |
| `memAvailableKb` | {'int': 3794} |
| `memTotalKb` | {'int': 3794} |
| `otherPssKb` | {'int': 3794} |
| `processes` | {'int': 3794} |
| `pssFallbackProcesses` | {'int': 3794} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
