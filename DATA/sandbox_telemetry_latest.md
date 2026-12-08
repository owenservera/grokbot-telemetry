# sandbox_telemetry_parse — 2026-12-08 05:42:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2612742 lines=5785
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5773 |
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
| `chromeBrowserPssKb` | {'int': 5773} |
| `chromeGpuPssKb` | {'int': 5773} |
| `chromeOtherPssKb` | {'int': 5773} |
| `chromeProcesses` | {'int': 5773} |
| `chromeProfiles` | {'int': 5773} |
| `chromeRendererMaxPssKb` | {'int': 5773} |
| `chromeRendererPssKb` | {'int': 5773} |
| `chromeRenderers` | {'int': 5773} |
| `chromeTabs` | {'int': 5773} |
| `chromeTabsProbedProfiles` | {'int': 5773} |
| `chromeUtilityPssKb` | {'int': 5773} |
| `desktopPssKb` | {'int': 5773} |
| `hostPssKb` | {'int': 5773} |
| `kind` | {'str': 5773} |
| `memAvailableKb` | {'int': 5773} |
| `memTotalKb` | {'int': 5773} |
| `otherPssKb` | {'int': 5773} |
| `processes` | {'int': 5773} |
| `pssFallbackProcesses` | {'int': 5773} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
