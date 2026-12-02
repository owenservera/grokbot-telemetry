# sandbox_telemetry_parse — 2026-12-02 05:44:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2636526 lines=5836
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5826 |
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
| `chromeBrowserPssKb` | {'int': 5826} |
| `chromeGpuPssKb` | {'int': 5826} |
| `chromeOtherPssKb` | {'int': 5826} |
| `chromeProcesses` | {'int': 5826} |
| `chromeProfiles` | {'int': 5826} |
| `chromeRendererMaxPssKb` | {'int': 5826} |
| `chromeRendererPssKb` | {'int': 5826} |
| `chromeRenderers` | {'int': 5826} |
| `chromeTabs` | {'int': 5826} |
| `chromeTabsProbedProfiles` | {'int': 5826} |
| `chromeUtilityPssKb` | {'int': 5826} |
| `desktopPssKb` | {'int': 5826} |
| `hostPssKb` | {'int': 5826} |
| `kind` | {'str': 5826} |
| `memAvailableKb` | {'int': 5826} |
| `memTotalKb` | {'int': 5826} |
| `otherPssKb` | {'int': 5826} |
| `processes` | {'int': 5826} |
| `pssFallbackProcesses` | {'int': 5826} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
