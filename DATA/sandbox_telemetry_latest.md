# sandbox_telemetry_parse — 2026-12-03 23:28:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=634031 lines=1410
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1400 |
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
| `chromeBrowserPssKb` | {'int': 1400} |
| `chromeGpuPssKb` | {'int': 1400} |
| `chromeOtherPssKb` | {'int': 1400} |
| `chromeProcesses` | {'int': 1400} |
| `chromeProfiles` | {'int': 1400} |
| `chromeRendererMaxPssKb` | {'int': 1400} |
| `chromeRendererPssKb` | {'int': 1400} |
| `chromeRenderers` | {'int': 1400} |
| `chromeTabs` | {'int': 1400} |
| `chromeTabsProbedProfiles` | {'int': 1400} |
| `chromeUtilityPssKb` | {'int': 1400} |
| `desktopPssKb` | {'int': 1400} |
| `hostPssKb` | {'int': 1400} |
| `kind` | {'str': 1400} |
| `memAvailableKb` | {'int': 1400} |
| `memTotalKb` | {'int': 1400} |
| `otherPssKb` | {'int': 1400} |
| `processes` | {'int': 1400} |
| `pssFallbackProcesses` | {'int': 1400} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
