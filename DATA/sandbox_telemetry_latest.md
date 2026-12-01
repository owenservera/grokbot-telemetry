# sandbox_telemetry_parse — 2026-12-01 08:56:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2241588 lines=4961
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4953 |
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
| `chromeBrowserPssKb` | {'int': 4953} |
| `chromeGpuPssKb` | {'int': 4953} |
| `chromeOtherPssKb` | {'int': 4953} |
| `chromeProcesses` | {'int': 4953} |
| `chromeProfiles` | {'int': 4953} |
| `chromeRendererMaxPssKb` | {'int': 4953} |
| `chromeRendererPssKb` | {'int': 4953} |
| `chromeRenderers` | {'int': 4953} |
| `chromeTabs` | {'int': 4953} |
| `chromeTabsProbedProfiles` | {'int': 4953} |
| `chromeUtilityPssKb` | {'int': 4953} |
| `desktopPssKb` | {'int': 4953} |
| `hostPssKb` | {'int': 4953} |
| `kind` | {'str': 4953} |
| `memAvailableKb` | {'int': 4953} |
| `memTotalKb` | {'int': 4953} |
| `otherPssKb` | {'int': 4953} |
| `processes` | {'int': 4953} |
| `pssFallbackProcesses` | {'int': 4953} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
