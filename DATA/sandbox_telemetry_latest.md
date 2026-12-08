# sandbox_telemetry_parse — 2026-12-08 07:05:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2642586 lines=5851
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5839 |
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
| `chromeBrowserPssKb` | {'int': 5839} |
| `chromeGpuPssKb` | {'int': 5839} |
| `chromeOtherPssKb` | {'int': 5839} |
| `chromeProcesses` | {'int': 5839} |
| `chromeProfiles` | {'int': 5839} |
| `chromeRendererMaxPssKb` | {'int': 5839} |
| `chromeRendererPssKb` | {'int': 5839} |
| `chromeRenderers` | {'int': 5839} |
| `chromeTabs` | {'int': 5839} |
| `chromeTabsProbedProfiles` | {'int': 5839} |
| `chromeUtilityPssKb` | {'int': 5839} |
| `desktopPssKb` | {'int': 5839} |
| `hostPssKb` | {'int': 5839} |
| `kind` | {'str': 5839} |
| `memAvailableKb` | {'int': 5839} |
| `memTotalKb` | {'int': 5839} |
| `otherPssKb` | {'int': 5839} |
| `processes` | {'int': 5839} |
| `pssFallbackProcesses` | {'int': 5839} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
