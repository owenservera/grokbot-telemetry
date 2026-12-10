# sandbox_telemetry_parse — 2026-12-10 17:02:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3799620 lines=8413
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8395 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8395} |
| `chromeGpuPssKb` | {'int': 8395} |
| `chromeOtherPssKb` | {'int': 8395} |
| `chromeProcesses` | {'int': 8395} |
| `chromeProfiles` | {'int': 8395} |
| `chromeRendererMaxPssKb` | {'int': 8395} |
| `chromeRendererPssKb` | {'int': 8395} |
| `chromeRenderers` | {'int': 8395} |
| `chromeTabs` | {'int': 8395} |
| `chromeTabsProbedProfiles` | {'int': 8395} |
| `chromeUtilityPssKb` | {'int': 8395} |
| `desktopPssKb` | {'int': 8395} |
| `hostPssKb` | {'int': 8395} |
| `kind` | {'str': 8395} |
| `memAvailableKb` | {'int': 8395} |
| `memTotalKb` | {'int': 8395} |
| `otherPssKb` | {'int': 8395} |
| `processes` | {'int': 8395} |
| `pssFallbackProcesses` | {'int': 8395} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
