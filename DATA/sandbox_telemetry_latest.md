# sandbox_telemetry_parse — 2026-12-02 05:22:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2627933 lines=5817
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5807 |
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
| `chromeBrowserPssKb` | {'int': 5807} |
| `chromeGpuPssKb` | {'int': 5807} |
| `chromeOtherPssKb` | {'int': 5807} |
| `chromeProcesses` | {'int': 5807} |
| `chromeProfiles` | {'int': 5807} |
| `chromeRendererMaxPssKb` | {'int': 5807} |
| `chromeRendererPssKb` | {'int': 5807} |
| `chromeRenderers` | {'int': 5807} |
| `chromeTabs` | {'int': 5807} |
| `chromeTabsProbedProfiles` | {'int': 5807} |
| `chromeUtilityPssKb` | {'int': 5807} |
| `desktopPssKb` | {'int': 5807} |
| `hostPssKb` | {'int': 5807} |
| `kind` | {'str': 5807} |
| `memAvailableKb` | {'int': 5807} |
| `memTotalKb` | {'int': 5807} |
| `otherPssKb` | {'int': 5807} |
| `processes` | {'int': 5807} |
| `pssFallbackProcesses` | {'int': 5807} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
