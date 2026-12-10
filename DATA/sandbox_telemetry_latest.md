# sandbox_telemetry_parse — 2026-12-10 11:18:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3682621 lines=8153
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8137 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 8137} |
| `chromeGpuPssKb` | {'int': 8137} |
| `chromeOtherPssKb` | {'int': 8137} |
| `chromeProcesses` | {'int': 8137} |
| `chromeProfiles` | {'int': 8137} |
| `chromeRendererMaxPssKb` | {'int': 8137} |
| `chromeRendererPssKb` | {'int': 8137} |
| `chromeRenderers` | {'int': 8137} |
| `chromeTabs` | {'int': 8137} |
| `chromeTabsProbedProfiles` | {'int': 8137} |
| `chromeUtilityPssKb` | {'int': 8137} |
| `desktopPssKb` | {'int': 8137} |
| `hostPssKb` | {'int': 8137} |
| `kind` | {'str': 8137} |
| `memAvailableKb` | {'int': 8137} |
| `memTotalKb` | {'int': 8137} |
| `otherPssKb` | {'int': 8137} |
| `processes` | {'int': 8137} |
| `pssFallbackProcesses` | {'int': 8137} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
