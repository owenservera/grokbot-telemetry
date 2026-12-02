# sandbox_telemetry_parse — 2026-12-02 03:33:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2595834 lines=5746
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5736 |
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
| `chromeBrowserPssKb` | {'int': 5736} |
| `chromeGpuPssKb` | {'int': 5736} |
| `chromeOtherPssKb` | {'int': 5736} |
| `chromeProcesses` | {'int': 5736} |
| `chromeProfiles` | {'int': 5736} |
| `chromeRendererMaxPssKb` | {'int': 5736} |
| `chromeRendererPssKb` | {'int': 5736} |
| `chromeRenderers` | {'int': 5736} |
| `chromeTabs` | {'int': 5736} |
| `chromeTabsProbedProfiles` | {'int': 5736} |
| `chromeUtilityPssKb` | {'int': 5736} |
| `desktopPssKb` | {'int': 5736} |
| `hostPssKb` | {'int': 5736} |
| `kind` | {'str': 5736} |
| `memAvailableKb` | {'int': 5736} |
| `memTotalKb` | {'int': 5736} |
| `otherPssKb` | {'int': 5736} |
| `processes` | {'int': 5736} |
| `pssFallbackProcesses` | {'int': 5736} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
