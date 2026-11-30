# sandbox_telemetry_parse — 2026-11-30 06:47:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1747186 lines=3868
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3860 |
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
| `chromeBrowserPssKb` | {'int': 3860} |
| `chromeGpuPssKb` | {'int': 3860} |
| `chromeOtherPssKb` | {'int': 3860} |
| `chromeProcesses` | {'int': 3860} |
| `chromeProfiles` | {'int': 3860} |
| `chromeRendererMaxPssKb` | {'int': 3860} |
| `chromeRendererPssKb` | {'int': 3860} |
| `chromeRenderers` | {'int': 3860} |
| `chromeTabs` | {'int': 3860} |
| `chromeTabsProbedProfiles` | {'int': 3860} |
| `chromeUtilityPssKb` | {'int': 3860} |
| `desktopPssKb` | {'int': 3860} |
| `hostPssKb` | {'int': 3860} |
| `kind` | {'str': 3860} |
| `memAvailableKb` | {'int': 3860} |
| `memTotalKb` | {'int': 3860} |
| `otherPssKb` | {'int': 3860} |
| `processes` | {'int': 3860} |
| `pssFallbackProcesses` | {'int': 3860} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
