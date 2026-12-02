# sandbox_telemetry_parse — 2026-12-02 03:47:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2599904 lines=5755
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5745 |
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
| `chromeBrowserPssKb` | {'int': 5745} |
| `chromeGpuPssKb` | {'int': 5745} |
| `chromeOtherPssKb` | {'int': 5745} |
| `chromeProcesses` | {'int': 5745} |
| `chromeProfiles` | {'int': 5745} |
| `chromeRendererMaxPssKb` | {'int': 5745} |
| `chromeRendererPssKb` | {'int': 5745} |
| `chromeRenderers` | {'int': 5745} |
| `chromeTabs` | {'int': 5745} |
| `chromeTabsProbedProfiles` | {'int': 5745} |
| `chromeUtilityPssKb` | {'int': 5745} |
| `desktopPssKb` | {'int': 5745} |
| `hostPssKb` | {'int': 5745} |
| `kind` | {'str': 5745} |
| `memAvailableKb` | {'int': 5745} |
| `memTotalKb` | {'int': 5745} |
| `otherPssKb` | {'int': 5745} |
| `processes` | {'int': 5745} |
| `pssFallbackProcesses` | {'int': 5745} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
