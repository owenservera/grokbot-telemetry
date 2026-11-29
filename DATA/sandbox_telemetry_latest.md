# sandbox_telemetry_parse — 2026-11-30 00:19:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1625067 lines=3598
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3590 |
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
| `chromeBrowserPssKb` | {'int': 3590} |
| `chromeGpuPssKb` | {'int': 3590} |
| `chromeOtherPssKb` | {'int': 3590} |
| `chromeProcesses` | {'int': 3590} |
| `chromeProfiles` | {'int': 3590} |
| `chromeRendererMaxPssKb` | {'int': 3590} |
| `chromeRendererPssKb` | {'int': 3590} |
| `chromeRenderers` | {'int': 3590} |
| `chromeTabs` | {'int': 3590} |
| `chromeTabsProbedProfiles` | {'int': 3590} |
| `chromeUtilityPssKb` | {'int': 3590} |
| `desktopPssKb` | {'int': 3590} |
| `hostPssKb` | {'int': 3590} |
| `kind` | {'str': 3590} |
| `memAvailableKb` | {'int': 3590} |
| `memTotalKb` | {'int': 3590} |
| `otherPssKb` | {'int': 3590} |
| `processes` | {'int': 3590} |
| `pssFallbackProcesses` | {'int': 3590} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
