# sandbox_telemetry_parse — 2026-12-10 01:12:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3470369 lines=7684
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7668 |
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
| `chromeBrowserPssKb` | {'int': 7668} |
| `chromeGpuPssKb` | {'int': 7668} |
| `chromeOtherPssKb` | {'int': 7668} |
| `chromeProcesses` | {'int': 7668} |
| `chromeProfiles` | {'int': 7668} |
| `chromeRendererMaxPssKb` | {'int': 7668} |
| `chromeRendererPssKb` | {'int': 7668} |
| `chromeRenderers` | {'int': 7668} |
| `chromeTabs` | {'int': 7668} |
| `chromeTabsProbedProfiles` | {'int': 7668} |
| `chromeUtilityPssKb` | {'int': 7668} |
| `desktopPssKb` | {'int': 7668} |
| `hostPssKb` | {'int': 7668} |
| `kind` | {'str': 7668} |
| `memAvailableKb` | {'int': 7668} |
| `memTotalKb` | {'int': 7668} |
| `otherPssKb` | {'int': 7668} |
| `processes` | {'int': 7668} |
| `pssFallbackProcesses` | {'int': 7668} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
