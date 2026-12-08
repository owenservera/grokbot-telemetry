# sandbox_telemetry_parse — 2026-12-08 04:42:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2589186 lines=5733
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5721 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 5721} |
| `chromeGpuPssKb` | {'int': 5721} |
| `chromeOtherPssKb` | {'int': 5721} |
| `chromeProcesses` | {'int': 5721} |
| `chromeProfiles` | {'int': 5721} |
| `chromeRendererMaxPssKb` | {'int': 5721} |
| `chromeRendererPssKb` | {'int': 5721} |
| `chromeRenderers` | {'int': 5721} |
| `chromeTabs` | {'int': 5721} |
| `chromeTabsProbedProfiles` | {'int': 5721} |
| `chromeUtilityPssKb` | {'int': 5721} |
| `desktopPssKb` | {'int': 5721} |
| `hostPssKb` | {'int': 5721} |
| `kind` | {'str': 5721} |
| `memAvailableKb` | {'int': 5721} |
| `memTotalKb` | {'int': 5721} |
| `otherPssKb` | {'int': 5721} |
| `processes` | {'int': 5721} |
| `pssFallbackProcesses` | {'int': 5721} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
