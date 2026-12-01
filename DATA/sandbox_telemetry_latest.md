# sandbox_telemetry_parse — 2026-12-01 12:17:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2309422 lines=5111
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5103 |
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
| `chromeBrowserPssKb` | {'int': 5103} |
| `chromeGpuPssKb` | {'int': 5103} |
| `chromeOtherPssKb` | {'int': 5103} |
| `chromeProcesses` | {'int': 5103} |
| `chromeProfiles` | {'int': 5103} |
| `chromeRendererMaxPssKb` | {'int': 5103} |
| `chromeRendererPssKb` | {'int': 5103} |
| `chromeRenderers` | {'int': 5103} |
| `chromeTabs` | {'int': 5103} |
| `chromeTabsProbedProfiles` | {'int': 5103} |
| `chromeUtilityPssKb` | {'int': 5103} |
| `desktopPssKb` | {'int': 5103} |
| `hostPssKb` | {'int': 5103} |
| `kind` | {'str': 5103} |
| `memAvailableKb` | {'int': 5103} |
| `memTotalKb` | {'int': 5103} |
| `otherPssKb` | {'int': 5103} |
| `processes` | {'int': 5103} |
| `pssFallbackProcesses` | {'int': 5103} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
