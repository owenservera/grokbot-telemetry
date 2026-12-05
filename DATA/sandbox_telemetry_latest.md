# sandbox_telemetry_parse — 2026-12-05 04:47:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1190848 lines=2643
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2631 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 2631} |
| `chromeGpuPssKb` | {'int': 2631} |
| `chromeOtherPssKb` | {'int': 2631} |
| `chromeProcesses` | {'int': 2631} |
| `chromeProfiles` | {'int': 2631} |
| `chromeRendererMaxPssKb` | {'int': 2631} |
| `chromeRendererPssKb` | {'int': 2631} |
| `chromeRenderers` | {'int': 2631} |
| `chromeTabs` | {'int': 2631} |
| `chromeTabsProbedProfiles` | {'int': 2631} |
| `chromeUtilityPssKb` | {'int': 2631} |
| `desktopPssKb` | {'int': 2631} |
| `hostPssKb` | {'int': 2631} |
| `kind` | {'str': 2631} |
| `memAvailableKb` | {'int': 2631} |
| `memTotalKb` | {'int': 2631} |
| `otherPssKb` | {'int': 2631} |
| `processes` | {'int': 2631} |
| `pssFallbackProcesses` | {'int': 2631} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
