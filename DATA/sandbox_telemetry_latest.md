# sandbox_telemetry_parse — 2026-12-02 02:24:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2570969 lines=5691
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5681 |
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
| `chromeBrowserPssKb` | {'int': 5681} |
| `chromeGpuPssKb` | {'int': 5681} |
| `chromeOtherPssKb` | {'int': 5681} |
| `chromeProcesses` | {'int': 5681} |
| `chromeProfiles` | {'int': 5681} |
| `chromeRendererMaxPssKb` | {'int': 5681} |
| `chromeRendererPssKb` | {'int': 5681} |
| `chromeRenderers` | {'int': 5681} |
| `chromeTabs` | {'int': 5681} |
| `chromeTabsProbedProfiles` | {'int': 5681} |
| `chromeUtilityPssKb` | {'int': 5681} |
| `desktopPssKb` | {'int': 5681} |
| `hostPssKb` | {'int': 5681} |
| `kind` | {'str': 5681} |
| `memAvailableKb` | {'int': 5681} |
| `memTotalKb` | {'int': 5681} |
| `otherPssKb` | {'int': 5681} |
| `processes` | {'int': 5681} |
| `pssFallbackProcesses` | {'int': 5681} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
