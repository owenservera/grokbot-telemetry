# sandbox_telemetry_parse — 2026-12-02 07:46:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2677685 lines=5927
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5917 |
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
| `chromeBrowserPssKb` | {'int': 5917} |
| `chromeGpuPssKb` | {'int': 5917} |
| `chromeOtherPssKb` | {'int': 5917} |
| `chromeProcesses` | {'int': 5917} |
| `chromeProfiles` | {'int': 5917} |
| `chromeRendererMaxPssKb` | {'int': 5917} |
| `chromeRendererPssKb` | {'int': 5917} |
| `chromeRenderers` | {'int': 5917} |
| `chromeTabs` | {'int': 5917} |
| `chromeTabsProbedProfiles` | {'int': 5917} |
| `chromeUtilityPssKb` | {'int': 5917} |
| `desktopPssKb` | {'int': 5917} |
| `hostPssKb` | {'int': 5917} |
| `kind` | {'str': 5917} |
| `memAvailableKb` | {'int': 5917} |
| `memTotalKb` | {'int': 5917} |
| `otherPssKb` | {'int': 5917} |
| `processes` | {'int': 5917} |
| `pssFallbackProcesses` | {'int': 5917} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
