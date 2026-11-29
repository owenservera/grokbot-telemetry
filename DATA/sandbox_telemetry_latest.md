# sandbox_telemetry_parse — 2026-11-29 15:42:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1454403 lines=3221
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3213 |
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
| `chromeBrowserPssKb` | {'int': 3213} |
| `chromeGpuPssKb` | {'int': 3213} |
| `chromeOtherPssKb` | {'int': 3213} |
| `chromeProcesses` | {'int': 3213} |
| `chromeProfiles` | {'int': 3213} |
| `chromeRendererMaxPssKb` | {'int': 3213} |
| `chromeRendererPssKb` | {'int': 3213} |
| `chromeRenderers` | {'int': 3213} |
| `chromeTabs` | {'int': 3213} |
| `chromeTabsProbedProfiles` | {'int': 3213} |
| `chromeUtilityPssKb` | {'int': 3213} |
| `desktopPssKb` | {'int': 3213} |
| `hostPssKb` | {'int': 3213} |
| `kind` | {'str': 3213} |
| `memAvailableKb` | {'int': 3213} |
| `memTotalKb` | {'int': 3213} |
| `otherPssKb` | {'int': 3213} |
| `processes` | {'int': 3213} |
| `pssFallbackProcesses` | {'int': 3213} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
