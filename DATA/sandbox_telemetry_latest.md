# sandbox_telemetry_parse — 2026-12-02 14:56:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2818334 lines=6238
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6228 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 6228} |
| `chromeGpuPssKb` | {'int': 6228} |
| `chromeOtherPssKb` | {'int': 6228} |
| `chromeProcesses` | {'int': 6228} |
| `chromeProfiles` | {'int': 6228} |
| `chromeRendererMaxPssKb` | {'int': 6228} |
| `chromeRendererPssKb` | {'int': 6228} |
| `chromeRenderers` | {'int': 6228} |
| `chromeTabs` | {'int': 6228} |
| `chromeTabsProbedProfiles` | {'int': 6228} |
| `chromeUtilityPssKb` | {'int': 6228} |
| `desktopPssKb` | {'int': 6228} |
| `hostPssKb` | {'int': 6228} |
| `kind` | {'str': 6228} |
| `memAvailableKb` | {'int': 6228} |
| `memTotalKb` | {'int': 6228} |
| `otherPssKb` | {'int': 6228} |
| `processes` | {'int': 6228} |
| `pssFallbackProcesses` | {'int': 6228} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
