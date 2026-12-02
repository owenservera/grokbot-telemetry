# sandbox_telemetry_parse — 2026-12-02 02:10:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2566449 lines=5681
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5671 |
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
| `chromeBrowserPssKb` | {'int': 5671} |
| `chromeGpuPssKb` | {'int': 5671} |
| `chromeOtherPssKb` | {'int': 5671} |
| `chromeProcesses` | {'int': 5671} |
| `chromeProfiles` | {'int': 5671} |
| `chromeRendererMaxPssKb` | {'int': 5671} |
| `chromeRendererPssKb` | {'int': 5671} |
| `chromeRenderers` | {'int': 5671} |
| `chromeTabs` | {'int': 5671} |
| `chromeTabsProbedProfiles` | {'int': 5671} |
| `chromeUtilityPssKb` | {'int': 5671} |
| `desktopPssKb` | {'int': 5671} |
| `hostPssKb` | {'int': 5671} |
| `kind` | {'str': 5671} |
| `memAvailableKb` | {'int': 5671} |
| `memTotalKb` | {'int': 5671} |
| `otherPssKb` | {'int': 5671} |
| `processes` | {'int': 5671} |
| `pssFallbackProcesses` | {'int': 5671} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
