# sandbox_telemetry_parse — 2026-12-02 02:13:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2567805 lines=5684
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5674 |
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
| `chromeBrowserPssKb` | {'int': 5674} |
| `chromeGpuPssKb` | {'int': 5674} |
| `chromeOtherPssKb` | {'int': 5674} |
| `chromeProcesses` | {'int': 5674} |
| `chromeProfiles` | {'int': 5674} |
| `chromeRendererMaxPssKb` | {'int': 5674} |
| `chromeRendererPssKb` | {'int': 5674} |
| `chromeRenderers` | {'int': 5674} |
| `chromeTabs` | {'int': 5674} |
| `chromeTabsProbedProfiles` | {'int': 5674} |
| `chromeUtilityPssKb` | {'int': 5674} |
| `desktopPssKb` | {'int': 5674} |
| `hostPssKb` | {'int': 5674} |
| `kind` | {'str': 5674} |
| `memAvailableKb` | {'int': 5674} |
| `memTotalKb` | {'int': 5674} |
| `otherPssKb` | {'int': 5674} |
| `processes` | {'int': 5674} |
| `pssFallbackProcesses` | {'int': 5674} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
