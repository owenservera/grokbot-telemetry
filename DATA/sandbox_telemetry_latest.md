# sandbox_telemetry_parse — 2026-12-06 10:31:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1728991 lines=3833
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3821 |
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
| `chromeBrowserPssKb` | {'int': 3821} |
| `chromeGpuPssKb` | {'int': 3821} |
| `chromeOtherPssKb` | {'int': 3821} |
| `chromeProcesses` | {'int': 3821} |
| `chromeProfiles` | {'int': 3821} |
| `chromeRendererMaxPssKb` | {'int': 3821} |
| `chromeRendererPssKb` | {'int': 3821} |
| `chromeRenderers` | {'int': 3821} |
| `chromeTabs` | {'int': 3821} |
| `chromeTabsProbedProfiles` | {'int': 3821} |
| `chromeUtilityPssKb` | {'int': 3821} |
| `desktopPssKb` | {'int': 3821} |
| `hostPssKb` | {'int': 3821} |
| `kind` | {'str': 3821} |
| `memAvailableKb` | {'int': 3821} |
| `memTotalKb` | {'int': 3821} |
| `otherPssKb` | {'int': 3821} |
| `processes` | {'int': 3821} |
| `pssFallbackProcesses` | {'int': 3821} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
