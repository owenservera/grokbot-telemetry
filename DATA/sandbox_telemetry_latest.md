# sandbox_telemetry_parse — 2026-12-02 04:48:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2621604 lines=5803
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5793 |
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
| `chromeBrowserPssKb` | {'int': 5793} |
| `chromeGpuPssKb` | {'int': 5793} |
| `chromeOtherPssKb` | {'int': 5793} |
| `chromeProcesses` | {'int': 5793} |
| `chromeProfiles` | {'int': 5793} |
| `chromeRendererMaxPssKb` | {'int': 5793} |
| `chromeRendererPssKb` | {'int': 5793} |
| `chromeRenderers` | {'int': 5793} |
| `chromeTabs` | {'int': 5793} |
| `chromeTabsProbedProfiles` | {'int': 5793} |
| `chromeUtilityPssKb` | {'int': 5793} |
| `desktopPssKb` | {'int': 5793} |
| `hostPssKb` | {'int': 5793} |
| `kind` | {'str': 5793} |
| `memAvailableKb` | {'int': 5793} |
| `memTotalKb` | {'int': 5793} |
| `otherPssKb` | {'int': 5793} |
| `processes` | {'int': 5793} |
| `pssFallbackProcesses` | {'int': 5793} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
