# sandbox_telemetry_parse — 2026-12-02 20:01:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=95792 lines=220
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 210 |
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
| `chromeBrowserPssKb` | {'int': 210} |
| `chromeGpuPssKb` | {'int': 210} |
| `chromeOtherPssKb` | {'int': 210} |
| `chromeProcesses` | {'int': 210} |
| `chromeProfiles` | {'int': 210} |
| `chromeRendererMaxPssKb` | {'int': 210} |
| `chromeRendererPssKb` | {'int': 210} |
| `chromeRenderers` | {'int': 210} |
| `chromeTabs` | {'int': 210} |
| `chromeTabsProbedProfiles` | {'int': 210} |
| `chromeUtilityPssKb` | {'int': 210} |
| `desktopPssKb` | {'int': 210} |
| `hostPssKb` | {'int': 210} |
| `kind` | {'str': 210} |
| `memAvailableKb` | {'int': 210} |
| `memTotalKb` | {'int': 210} |
| `otherPssKb` | {'int': 210} |
| `processes` | {'int': 210} |
| `pssFallbackProcesses` | {'int': 210} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
