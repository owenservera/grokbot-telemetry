# sandbox_telemetry_parse — 2026-12-05 22:06:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1493820 lines=3313
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3301 |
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
| `chromeBrowserPssKb` | {'int': 3301} |
| `chromeGpuPssKb` | {'int': 3301} |
| `chromeOtherPssKb` | {'int': 3301} |
| `chromeProcesses` | {'int': 3301} |
| `chromeProfiles` | {'int': 3301} |
| `chromeRendererMaxPssKb` | {'int': 3301} |
| `chromeRendererPssKb` | {'int': 3301} |
| `chromeRenderers` | {'int': 3301} |
| `chromeTabs` | {'int': 3301} |
| `chromeTabsProbedProfiles` | {'int': 3301} |
| `chromeUtilityPssKb` | {'int': 3301} |
| `desktopPssKb` | {'int': 3301} |
| `hostPssKb` | {'int': 3301} |
| `kind` | {'str': 3301} |
| `memAvailableKb` | {'int': 3301} |
| `memTotalKb` | {'int': 3301} |
| `otherPssKb` | {'int': 3301} |
| `processes` | {'int': 3301} |
| `pssFallbackProcesses` | {'int': 3301} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
