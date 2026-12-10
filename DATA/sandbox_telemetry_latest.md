# sandbox_telemetry_parse — 2026-12-10 23:45:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3937302 lines=8717
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8699 |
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
| `chromeBrowserPssKb` | {'int': 8699} |
| `chromeGpuPssKb` | {'int': 8699} |
| `chromeOtherPssKb` | {'int': 8699} |
| `chromeProcesses` | {'int': 8699} |
| `chromeProfiles` | {'int': 8699} |
| `chromeRendererMaxPssKb` | {'int': 8699} |
| `chromeRendererPssKb` | {'int': 8699} |
| `chromeRenderers` | {'int': 8699} |
| `chromeTabs` | {'int': 8699} |
| `chromeTabsProbedProfiles` | {'int': 8699} |
| `chromeUtilityPssKb` | {'int': 8699} |
| `desktopPssKb` | {'int': 8699} |
| `hostPssKb` | {'int': 8699} |
| `kind` | {'str': 8699} |
| `memAvailableKb` | {'int': 8699} |
| `memTotalKb` | {'int': 8699} |
| `otherPssKb` | {'int': 8699} |
| `processes` | {'int': 8699} |
| `pssFallbackProcesses` | {'int': 8699} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
