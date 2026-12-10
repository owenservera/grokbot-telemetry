# sandbox_telemetry_parse — 2026-12-10 07:59:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3616045 lines=8006
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7990 |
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
| `chromeBrowserPssKb` | {'int': 7990} |
| `chromeGpuPssKb` | {'int': 7990} |
| `chromeOtherPssKb` | {'int': 7990} |
| `chromeProcesses` | {'int': 7990} |
| `chromeProfiles` | {'int': 7990} |
| `chromeRendererMaxPssKb` | {'int': 7990} |
| `chromeRendererPssKb` | {'int': 7990} |
| `chromeRenderers` | {'int': 7990} |
| `chromeTabs` | {'int': 7990} |
| `chromeTabsProbedProfiles` | {'int': 7990} |
| `chromeUtilityPssKb` | {'int': 7990} |
| `desktopPssKb` | {'int': 7990} |
| `hostPssKb` | {'int': 7990} |
| `kind` | {'str': 7990} |
| `memAvailableKb` | {'int': 7990} |
| `memTotalKb` | {'int': 7990} |
| `otherPssKb` | {'int': 7990} |
| `processes` | {'int': 7990} |
| `pssFallbackProcesses` | {'int': 7990} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
