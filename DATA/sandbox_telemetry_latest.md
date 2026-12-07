# sandbox_telemetry_parse — 2026-12-07 07:37:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2146290 lines=4755
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4743 |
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
| `chromeBrowserPssKb` | {'int': 4743} |
| `chromeGpuPssKb` | {'int': 4743} |
| `chromeOtherPssKb` | {'int': 4743} |
| `chromeProcesses` | {'int': 4743} |
| `chromeProfiles` | {'int': 4743} |
| `chromeRendererMaxPssKb` | {'int': 4743} |
| `chromeRendererPssKb` | {'int': 4743} |
| `chromeRenderers` | {'int': 4743} |
| `chromeTabs` | {'int': 4743} |
| `chromeTabsProbedProfiles` | {'int': 4743} |
| `chromeUtilityPssKb` | {'int': 4743} |
| `desktopPssKb` | {'int': 4743} |
| `hostPssKb` | {'int': 4743} |
| `kind` | {'str': 4743} |
| `memAvailableKb` | {'int': 4743} |
| `memTotalKb` | {'int': 4743} |
| `otherPssKb` | {'int': 4743} |
| `processes` | {'int': 4743} |
| `pssFallbackProcesses` | {'int': 4743} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
