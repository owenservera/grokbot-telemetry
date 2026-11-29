# sandbox_telemetry_parse — 2026-11-29 19:46:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1534105 lines=3397
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3389 |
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
| `chromeBrowserPssKb` | {'int': 3389} |
| `chromeGpuPssKb` | {'int': 3389} |
| `chromeOtherPssKb` | {'int': 3389} |
| `chromeProcesses` | {'int': 3389} |
| `chromeProfiles` | {'int': 3389} |
| `chromeRendererMaxPssKb` | {'int': 3389} |
| `chromeRendererPssKb` | {'int': 3389} |
| `chromeRenderers` | {'int': 3389} |
| `chromeTabs` | {'int': 3389} |
| `chromeTabsProbedProfiles` | {'int': 3389} |
| `chromeUtilityPssKb` | {'int': 3389} |
| `desktopPssKb` | {'int': 3389} |
| `hostPssKb` | {'int': 3389} |
| `kind` | {'str': 3389} |
| `memAvailableKb` | {'int': 3389} |
| `memTotalKb` | {'int': 3389} |
| `otherPssKb` | {'int': 3389} |
| `processes` | {'int': 3389} |
| `pssFallbackProcesses` | {'int': 3389} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
