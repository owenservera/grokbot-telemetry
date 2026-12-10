# sandbox_telemetry_parse — 2026-12-10 09:20:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3644579 lines=8069
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8053 |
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
| `chromeBrowserPssKb` | {'int': 8053} |
| `chromeGpuPssKb` | {'int': 8053} |
| `chromeOtherPssKb` | {'int': 8053} |
| `chromeProcesses` | {'int': 8053} |
| `chromeProfiles` | {'int': 8053} |
| `chromeRendererMaxPssKb` | {'int': 8053} |
| `chromeRendererPssKb` | {'int': 8053} |
| `chromeRenderers` | {'int': 8053} |
| `chromeTabs` | {'int': 8053} |
| `chromeTabsProbedProfiles` | {'int': 8053} |
| `chromeUtilityPssKb` | {'int': 8053} |
| `desktopPssKb` | {'int': 8053} |
| `hostPssKb` | {'int': 8053} |
| `kind` | {'str': 8053} |
| `memAvailableKb` | {'int': 8053} |
| `memTotalKb` | {'int': 8053} |
| `otherPssKb` | {'int': 8053} |
| `processes` | {'int': 8053} |
| `pssFallbackProcesses` | {'int': 8053} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
