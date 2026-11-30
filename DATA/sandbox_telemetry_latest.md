# sandbox_telemetry_parse — 2026-11-30 07:28:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1758944 lines=3894
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3886 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 3886} |
| `chromeGpuPssKb` | {'int': 3886} |
| `chromeOtherPssKb` | {'int': 3886} |
| `chromeProcesses` | {'int': 3886} |
| `chromeProfiles` | {'int': 3886} |
| `chromeRendererMaxPssKb` | {'int': 3886} |
| `chromeRendererPssKb` | {'int': 3886} |
| `chromeRenderers` | {'int': 3886} |
| `chromeTabs` | {'int': 3886} |
| `chromeTabsProbedProfiles` | {'int': 3886} |
| `chromeUtilityPssKb` | {'int': 3886} |
| `desktopPssKb` | {'int': 3886} |
| `hostPssKb` | {'int': 3886} |
| `kind` | {'str': 3886} |
| `memAvailableKb` | {'int': 3886} |
| `memTotalKb` | {'int': 3886} |
| `otherPssKb` | {'int': 3886} |
| `processes` | {'int': 3886} |
| `pssFallbackProcesses` | {'int': 3886} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
