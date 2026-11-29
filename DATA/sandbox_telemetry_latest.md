# sandbox_telemetry_parse — 2026-11-29 03:58:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1201050 lines=2661
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2653 |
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
| `chromeBrowserPssKb` | {'int': 2653} |
| `chromeGpuPssKb` | {'int': 2653} |
| `chromeOtherPssKb` | {'int': 2653} |
| `chromeProcesses` | {'int': 2653} |
| `chromeProfiles` | {'int': 2653} |
| `chromeRendererMaxPssKb` | {'int': 2653} |
| `chromeRendererPssKb` | {'int': 2653} |
| `chromeRenderers` | {'int': 2653} |
| `chromeTabs` | {'int': 2653} |
| `chromeTabsProbedProfiles` | {'int': 2653} |
| `chromeUtilityPssKb` | {'int': 2653} |
| `desktopPssKb` | {'int': 2653} |
| `hostPssKb` | {'int': 2653} |
| `kind` | {'str': 2653} |
| `memAvailableKb` | {'int': 2653} |
| `memTotalKb` | {'int': 2653} |
| `otherPssKb` | {'int': 2653} |
| `processes` | {'int': 2653} |
| `pssFallbackProcesses` | {'int': 2653} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
