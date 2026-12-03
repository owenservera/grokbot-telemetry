# sandbox_telemetry_parse — 2026-12-03 03:47:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=255922 lines=574
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 564 |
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
| `chromeBrowserPssKb` | {'int': 564} |
| `chromeGpuPssKb` | {'int': 564} |
| `chromeOtherPssKb` | {'int': 564} |
| `chromeProcesses` | {'int': 564} |
| `chromeProfiles` | {'int': 564} |
| `chromeRendererMaxPssKb` | {'int': 564} |
| `chromeRendererPssKb` | {'int': 564} |
| `chromeRenderers` | {'int': 564} |
| `chromeTabs` | {'int': 564} |
| `chromeTabsProbedProfiles` | {'int': 564} |
| `chromeUtilityPssKb` | {'int': 564} |
| `desktopPssKb` | {'int': 564} |
| `hostPssKb` | {'int': 564} |
| `kind` | {'str': 564} |
| `memAvailableKb` | {'int': 564} |
| `memTotalKb` | {'int': 564} |
| `otherPssKb` | {'int': 564} |
| `processes` | {'int': 564} |
| `pssFallbackProcesses` | {'int': 564} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
