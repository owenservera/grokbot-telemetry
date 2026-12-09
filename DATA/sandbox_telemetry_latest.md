# sandbox_telemetry_parse — 2026-12-10 00:07:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3447759 lines=7634
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7618 |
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
| `chromeBrowserPssKb` | {'int': 7618} |
| `chromeGpuPssKb` | {'int': 7618} |
| `chromeOtherPssKb` | {'int': 7618} |
| `chromeProcesses` | {'int': 7618} |
| `chromeProfiles` | {'int': 7618} |
| `chromeRendererMaxPssKb` | {'int': 7618} |
| `chromeRendererPssKb` | {'int': 7618} |
| `chromeRenderers` | {'int': 7618} |
| `chromeTabs` | {'int': 7618} |
| `chromeTabsProbedProfiles` | {'int': 7618} |
| `chromeUtilityPssKb` | {'int': 7618} |
| `desktopPssKb` | {'int': 7618} |
| `hostPssKb` | {'int': 7618} |
| `kind` | {'str': 7618} |
| `memAvailableKb` | {'int': 7618} |
| `memTotalKb` | {'int': 7618} |
| `otherPssKb` | {'int': 7618} |
| `processes` | {'int': 7618} |
| `pssFallbackProcesses` | {'int': 7618} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
