# sandbox_telemetry_parse — 2026-12-08 06:16:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2624502 lines=5811
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5799 |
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
| `chromeBrowserPssKb` | {'int': 5799} |
| `chromeGpuPssKb` | {'int': 5799} |
| `chromeOtherPssKb` | {'int': 5799} |
| `chromeProcesses` | {'int': 5799} |
| `chromeProfiles` | {'int': 5799} |
| `chromeRendererMaxPssKb` | {'int': 5799} |
| `chromeRendererPssKb` | {'int': 5799} |
| `chromeRenderers` | {'int': 5799} |
| `chromeTabs` | {'int': 5799} |
| `chromeTabsProbedProfiles` | {'int': 5799} |
| `chromeUtilityPssKb` | {'int': 5799} |
| `desktopPssKb` | {'int': 5799} |
| `hostPssKb` | {'int': 5799} |
| `kind` | {'str': 5799} |
| `memAvailableKb` | {'int': 5799} |
| `memTotalKb` | {'int': 5799} |
| `otherPssKb` | {'int': 5799} |
| `processes` | {'int': 5799} |
| `pssFallbackProcesses` | {'int': 5799} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
