# sandbox_telemetry_parse — 2026-12-08 01:37:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2519920 lines=5580
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5568 |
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
| `chromeBrowserPssKb` | {'int': 5568} |
| `chromeGpuPssKb` | {'int': 5568} |
| `chromeOtherPssKb` | {'int': 5568} |
| `chromeProcesses` | {'int': 5568} |
| `chromeProfiles` | {'int': 5568} |
| `chromeRendererMaxPssKb` | {'int': 5568} |
| `chromeRendererPssKb` | {'int': 5568} |
| `chromeRenderers` | {'int': 5568} |
| `chromeTabs` | {'int': 5568} |
| `chromeTabsProbedProfiles` | {'int': 5568} |
| `chromeUtilityPssKb` | {'int': 5568} |
| `desktopPssKb` | {'int': 5568} |
| `hostPssKb` | {'int': 5568} |
| `kind` | {'str': 5568} |
| `memAvailableKb` | {'int': 5568} |
| `memTotalKb` | {'int': 5568} |
| `otherPssKb` | {'int': 5568} |
| `processes` | {'int': 5568} |
| `pssFallbackProcesses` | {'int': 5568} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
