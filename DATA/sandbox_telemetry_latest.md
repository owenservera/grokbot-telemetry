# sandbox_telemetry_parse — 2026-12-03 06:32:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=307466 lines=688
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 678 |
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
| `chromeBrowserPssKb` | {'int': 678} |
| `chromeGpuPssKb` | {'int': 678} |
| `chromeOtherPssKb` | {'int': 678} |
| `chromeProcesses` | {'int': 678} |
| `chromeProfiles` | {'int': 678} |
| `chromeRendererMaxPssKb` | {'int': 678} |
| `chromeRendererPssKb` | {'int': 678} |
| `chromeRenderers` | {'int': 678} |
| `chromeTabs` | {'int': 678} |
| `chromeTabsProbedProfiles` | {'int': 678} |
| `chromeUtilityPssKb` | {'int': 678} |
| `desktopPssKb` | {'int': 678} |
| `hostPssKb` | {'int': 678} |
| `kind` | {'str': 678} |
| `memAvailableKb` | {'int': 678} |
| `memTotalKb` | {'int': 678} |
| `otherPssKb` | {'int': 678} |
| `processes` | {'int': 678} |
| `pssFallbackProcesses` | {'int': 678} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
