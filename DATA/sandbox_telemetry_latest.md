# sandbox_telemetry_parse — 2026-12-02 06:47:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2656433 lines=5880
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5870 |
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
| `chromeBrowserPssKb` | {'int': 5870} |
| `chromeGpuPssKb` | {'int': 5870} |
| `chromeOtherPssKb` | {'int': 5870} |
| `chromeProcesses` | {'int': 5870} |
| `chromeProfiles` | {'int': 5870} |
| `chromeRendererMaxPssKb` | {'int': 5870} |
| `chromeRendererPssKb` | {'int': 5870} |
| `chromeRenderers` | {'int': 5870} |
| `chromeTabs` | {'int': 5870} |
| `chromeTabsProbedProfiles` | {'int': 5870} |
| `chromeUtilityPssKb` | {'int': 5870} |
| `desktopPssKb` | {'int': 5870} |
| `hostPssKb` | {'int': 5870} |
| `kind` | {'str': 5870} |
| `memAvailableKb` | {'int': 5870} |
| `memTotalKb` | {'int': 5870} |
| `otherPssKb` | {'int': 5870} |
| `processes` | {'int': 5870} |
| `pssFallbackProcesses` | {'int': 5870} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
