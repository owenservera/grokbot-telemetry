# sandbox_telemetry_parse — 2026-12-10 05:01:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3554037 lines=7869
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7853 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7853} |
| `chromeGpuPssKb` | {'int': 7853} |
| `chromeOtherPssKb` | {'int': 7853} |
| `chromeProcesses` | {'int': 7853} |
| `chromeProfiles` | {'int': 7853} |
| `chromeRendererMaxPssKb` | {'int': 7853} |
| `chromeRendererPssKb` | {'int': 7853} |
| `chromeRenderers` | {'int': 7853} |
| `chromeTabs` | {'int': 7853} |
| `chromeTabsProbedProfiles` | {'int': 7853} |
| `chromeUtilityPssKb` | {'int': 7853} |
| `desktopPssKb` | {'int': 7853} |
| `hostPssKb` | {'int': 7853} |
| `kind` | {'str': 7853} |
| `memAvailableKb` | {'int': 7853} |
| `memTotalKb` | {'int': 7853} |
| `otherPssKb` | {'int': 7853} |
| `processes` | {'int': 7853} |
| `pssFallbackProcesses` | {'int': 7853} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
