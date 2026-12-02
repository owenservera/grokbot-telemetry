# sandbox_telemetry_parse — 2026-12-02 04:18:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2608944 lines=5775
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5765 |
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
| `chromeBrowserPssKb` | {'int': 5765} |
| `chromeGpuPssKb` | {'int': 5765} |
| `chromeOtherPssKb` | {'int': 5765} |
| `chromeProcesses` | {'int': 5765} |
| `chromeProfiles` | {'int': 5765} |
| `chromeRendererMaxPssKb` | {'int': 5765} |
| `chromeRendererPssKb` | {'int': 5765} |
| `chromeRenderers` | {'int': 5765} |
| `chromeTabs` | {'int': 5765} |
| `chromeTabsProbedProfiles` | {'int': 5765} |
| `chromeUtilityPssKb` | {'int': 5765} |
| `desktopPssKb` | {'int': 5765} |
| `hostPssKb` | {'int': 5765} |
| `kind` | {'str': 5765} |
| `memAvailableKb` | {'int': 5765} |
| `memTotalKb` | {'int': 5765} |
| `otherPssKb` | {'int': 5765} |
| `processes` | {'int': 5765} |
| `pssFallbackProcesses` | {'int': 5765} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
