# sandbox_telemetry_parse — 2026-12-02 10:16:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2728326 lines=6039
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6029 |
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
| `chromeBrowserPssKb` | {'int': 6029} |
| `chromeGpuPssKb` | {'int': 6029} |
| `chromeOtherPssKb` | {'int': 6029} |
| `chromeProcesses` | {'int': 6029} |
| `chromeProfiles` | {'int': 6029} |
| `chromeRendererMaxPssKb` | {'int': 6029} |
| `chromeRendererPssKb` | {'int': 6029} |
| `chromeRenderers` | {'int': 6029} |
| `chromeTabs` | {'int': 6029} |
| `chromeTabsProbedProfiles` | {'int': 6029} |
| `chromeUtilityPssKb` | {'int': 6029} |
| `desktopPssKb` | {'int': 6029} |
| `hostPssKb` | {'int': 6029} |
| `kind` | {'str': 6029} |
| `memAvailableKb` | {'int': 6029} |
| `memTotalKb` | {'int': 6029} |
| `otherPssKb` | {'int': 6029} |
| `processes` | {'int': 6029} |
| `pssFallbackProcesses` | {'int': 6029} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
