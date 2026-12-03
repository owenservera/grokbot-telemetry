# sandbox_telemetry_parse — 2026-12-03 02:09:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=221534 lines=498
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 488 |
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
| `chromeBrowserPssKb` | {'int': 488} |
| `chromeGpuPssKb` | {'int': 488} |
| `chromeOtherPssKb` | {'int': 488} |
| `chromeProcesses` | {'int': 488} |
| `chromeProfiles` | {'int': 488} |
| `chromeRendererMaxPssKb` | {'int': 488} |
| `chromeRendererPssKb` | {'int': 488} |
| `chromeRenderers` | {'int': 488} |
| `chromeTabs` | {'int': 488} |
| `chromeTabsProbedProfiles` | {'int': 488} |
| `chromeUtilityPssKb` | {'int': 488} |
| `desktopPssKb` | {'int': 488} |
| `hostPssKb` | {'int': 488} |
| `kind` | {'str': 488} |
| `memAvailableKb` | {'int': 488} |
| `memTotalKb` | {'int': 488} |
| `otherPssKb` | {'int': 488} |
| `processes` | {'int': 488} |
| `pssFallbackProcesses` | {'int': 488} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
