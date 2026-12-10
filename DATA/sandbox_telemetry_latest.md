# sandbox_telemetry_parse — 2026-12-10 09:09:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3640503 lines=8060
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8044 |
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
| `chromeBrowserPssKb` | {'int': 8044} |
| `chromeGpuPssKb` | {'int': 8044} |
| `chromeOtherPssKb` | {'int': 8044} |
| `chromeProcesses` | {'int': 8044} |
| `chromeProfiles` | {'int': 8044} |
| `chromeRendererMaxPssKb` | {'int': 8044} |
| `chromeRendererPssKb` | {'int': 8044} |
| `chromeRenderers` | {'int': 8044} |
| `chromeTabs` | {'int': 8044} |
| `chromeTabsProbedProfiles` | {'int': 8044} |
| `chromeUtilityPssKb` | {'int': 8044} |
| `desktopPssKb` | {'int': 8044} |
| `hostPssKb` | {'int': 8044} |
| `kind` | {'str': 8044} |
| `memAvailableKb` | {'int': 8044} |
| `memTotalKb` | {'int': 8044} |
| `otherPssKb` | {'int': 8044} |
| `processes` | {'int': 8044} |
| `pssFallbackProcesses` | {'int': 8044} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
