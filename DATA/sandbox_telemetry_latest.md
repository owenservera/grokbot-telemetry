# sandbox_telemetry_parse — 2026-12-02 05:33:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2631549 lines=5825
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5815 |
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
| `chromeBrowserPssKb` | {'int': 5815} |
| `chromeGpuPssKb` | {'int': 5815} |
| `chromeOtherPssKb` | {'int': 5815} |
| `chromeProcesses` | {'int': 5815} |
| `chromeProfiles` | {'int': 5815} |
| `chromeRendererMaxPssKb` | {'int': 5815} |
| `chromeRendererPssKb` | {'int': 5815} |
| `chromeRenderers` | {'int': 5815} |
| `chromeTabs` | {'int': 5815} |
| `chromeTabsProbedProfiles` | {'int': 5815} |
| `chromeUtilityPssKb` | {'int': 5815} |
| `desktopPssKb` | {'int': 5815} |
| `hostPssKb` | {'int': 5815} |
| `kind` | {'str': 5815} |
| `memAvailableKb` | {'int': 5815} |
| `memTotalKb` | {'int': 5815} |
| `otherPssKb` | {'int': 5815} |
| `processes` | {'int': 5815} |
| `pssFallbackProcesses` | {'int': 5815} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
