# sandbox_telemetry_parse — 2026-12-02 10:34:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2735114 lines=6054
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6044 |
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
| `chromeBrowserPssKb` | {'int': 6044} |
| `chromeGpuPssKb` | {'int': 6044} |
| `chromeOtherPssKb` | {'int': 6044} |
| `chromeProcesses` | {'int': 6044} |
| `chromeProfiles` | {'int': 6044} |
| `chromeRendererMaxPssKb` | {'int': 6044} |
| `chromeRendererPssKb` | {'int': 6044} |
| `chromeRenderers` | {'int': 6044} |
| `chromeTabs` | {'int': 6044} |
| `chromeTabsProbedProfiles` | {'int': 6044} |
| `chromeUtilityPssKb` | {'int': 6044} |
| `desktopPssKb` | {'int': 6044} |
| `hostPssKb` | {'int': 6044} |
| `kind` | {'str': 6044} |
| `memAvailableKb` | {'int': 6044} |
| `memTotalKb` | {'int': 6044} |
| `otherPssKb` | {'int': 6044} |
| `processes` | {'int': 6044} |
| `pssFallbackProcesses` | {'int': 6044} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
