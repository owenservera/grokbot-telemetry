# sandbox_telemetry_parse — 2026-12-07 21:50:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2437061 lines=5397
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5385 |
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
| `chromeBrowserPssKb` | {'int': 5385} |
| `chromeGpuPssKb` | {'int': 5385} |
| `chromeOtherPssKb` | {'int': 5385} |
| `chromeProcesses` | {'int': 5385} |
| `chromeProfiles` | {'int': 5385} |
| `chromeRendererMaxPssKb` | {'int': 5385} |
| `chromeRendererPssKb` | {'int': 5385} |
| `chromeRenderers` | {'int': 5385} |
| `chromeTabs` | {'int': 5385} |
| `chromeTabsProbedProfiles` | {'int': 5385} |
| `chromeUtilityPssKb` | {'int': 5385} |
| `desktopPssKb` | {'int': 5385} |
| `hostPssKb` | {'int': 5385} |
| `kind` | {'str': 5385} |
| `memAvailableKb` | {'int': 5385} |
| `memTotalKb` | {'int': 5385} |
| `otherPssKb` | {'int': 5385} |
| `processes` | {'int': 5385} |
| `pssFallbackProcesses` | {'int': 5385} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
