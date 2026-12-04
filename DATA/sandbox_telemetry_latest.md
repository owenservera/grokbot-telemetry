# sandbox_telemetry_parse — 2026-12-04 03:02:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=699613 lines=1555
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1545 |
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
| `chromeBrowserPssKb` | {'int': 1545} |
| `chromeGpuPssKb` | {'int': 1545} |
| `chromeOtherPssKb` | {'int': 1545} |
| `chromeProcesses` | {'int': 1545} |
| `chromeProfiles` | {'int': 1545} |
| `chromeRendererMaxPssKb` | {'int': 1545} |
| `chromeRendererPssKb` | {'int': 1545} |
| `chromeRenderers` | {'int': 1545} |
| `chromeTabs` | {'int': 1545} |
| `chromeTabsProbedProfiles` | {'int': 1545} |
| `chromeUtilityPssKb` | {'int': 1545} |
| `desktopPssKb` | {'int': 1545} |
| `hostPssKb` | {'int': 1545} |
| `kind` | {'str': 1545} |
| `memAvailableKb` | {'int': 1545} |
| `memTotalKb` | {'int': 1545} |
| `otherPssKb` | {'int': 1545} |
| `processes` | {'int': 1545} |
| `pssFallbackProcesses` | {'int': 1545} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
