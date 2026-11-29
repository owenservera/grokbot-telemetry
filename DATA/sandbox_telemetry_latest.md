# sandbox_telemetry_parse — 2026-11-29 09:20:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1322298 lines=2929
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2921 |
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
| `chromeBrowserPssKb` | {'int': 2921} |
| `chromeGpuPssKb` | {'int': 2921} |
| `chromeOtherPssKb` | {'int': 2921} |
| `chromeProcesses` | {'int': 2921} |
| `chromeProfiles` | {'int': 2921} |
| `chromeRendererMaxPssKb` | {'int': 2921} |
| `chromeRendererPssKb` | {'int': 2921} |
| `chromeRenderers` | {'int': 2921} |
| `chromeTabs` | {'int': 2921} |
| `chromeTabsProbedProfiles` | {'int': 2921} |
| `chromeUtilityPssKb` | {'int': 2921} |
| `desktopPssKb` | {'int': 2921} |
| `hostPssKb` | {'int': 2921} |
| `kind` | {'str': 2921} |
| `memAvailableKb` | {'int': 2921} |
| `memTotalKb` | {'int': 2921} |
| `otherPssKb` | {'int': 2921} |
| `processes` | {'int': 2921} |
| `pssFallbackProcesses` | {'int': 2921} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
