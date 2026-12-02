# sandbox_telemetry_parse — 2026-12-02 09:50:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2718830 lines=6018
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6008 |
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
| `chromeBrowserPssKb` | {'int': 6008} |
| `chromeGpuPssKb` | {'int': 6008} |
| `chromeOtherPssKb` | {'int': 6008} |
| `chromeProcesses` | {'int': 6008} |
| `chromeProfiles` | {'int': 6008} |
| `chromeRendererMaxPssKb` | {'int': 6008} |
| `chromeRendererPssKb` | {'int': 6008} |
| `chromeRenderers` | {'int': 6008} |
| `chromeTabs` | {'int': 6008} |
| `chromeTabsProbedProfiles` | {'int': 6008} |
| `chromeUtilityPssKb` | {'int': 6008} |
| `desktopPssKb` | {'int': 6008} |
| `hostPssKb` | {'int': 6008} |
| `kind` | {'str': 6008} |
| `memAvailableKb` | {'int': 6008} |
| `memTotalKb` | {'int': 6008} |
| `otherPssKb` | {'int': 6008} |
| `processes` | {'int': 6008} |
| `pssFallbackProcesses` | {'int': 6008} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
