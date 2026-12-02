# sandbox_telemetry_parse — 2026-12-02 17:38:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=51009 lines=121
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 111 |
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
| `chromeBrowserPssKb` | {'int': 111} |
| `chromeGpuPssKb` | {'int': 111} |
| `chromeOtherPssKb` | {'int': 111} |
| `chromeProcesses` | {'int': 111} |
| `chromeProfiles` | {'int': 111} |
| `chromeRendererMaxPssKb` | {'int': 111} |
| `chromeRendererPssKb` | {'int': 111} |
| `chromeRenderers` | {'int': 111} |
| `chromeTabs` | {'int': 111} |
| `chromeTabsProbedProfiles` | {'int': 111} |
| `chromeUtilityPssKb` | {'int': 111} |
| `desktopPssKb` | {'int': 111} |
| `hostPssKb` | {'int': 111} |
| `kind` | {'str': 111} |
| `memAvailableKb` | {'int': 111} |
| `memTotalKb` | {'int': 111} |
| `otherPssKb` | {'int': 111} |
| `processes` | {'int': 111} |
| `pssFallbackProcesses` | {'int': 111} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
