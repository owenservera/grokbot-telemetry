# sandbox_telemetry_parse — 2026-12-02 08:39:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2693506 lines=5962
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5952 |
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
| `chromeBrowserPssKb` | {'int': 5952} |
| `chromeGpuPssKb` | {'int': 5952} |
| `chromeOtherPssKb` | {'int': 5952} |
| `chromeProcesses` | {'int': 5952} |
| `chromeProfiles` | {'int': 5952} |
| `chromeRendererMaxPssKb` | {'int': 5952} |
| `chromeRendererPssKb` | {'int': 5952} |
| `chromeRenderers` | {'int': 5952} |
| `chromeTabs` | {'int': 5952} |
| `chromeTabsProbedProfiles` | {'int': 5952} |
| `chromeUtilityPssKb` | {'int': 5952} |
| `desktopPssKb` | {'int': 5952} |
| `hostPssKb` | {'int': 5952} |
| `kind` | {'str': 5952} |
| `memAvailableKb` | {'int': 5952} |
| `memTotalKb` | {'int': 5952} |
| `otherPssKb` | {'int': 5952} |
| `processes` | {'int': 5952} |
| `pssFallbackProcesses` | {'int': 5952} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
