# sandbox_telemetry_parse — 2026-12-08 04:05:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2576960 lines=5706
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5694 |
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
| `chromeBrowserPssKb` | {'int': 5694} |
| `chromeGpuPssKb` | {'int': 5694} |
| `chromeOtherPssKb` | {'int': 5694} |
| `chromeProcesses` | {'int': 5694} |
| `chromeProfiles` | {'int': 5694} |
| `chromeRendererMaxPssKb` | {'int': 5694} |
| `chromeRendererPssKb` | {'int': 5694} |
| `chromeRenderers` | {'int': 5694} |
| `chromeTabs` | {'int': 5694} |
| `chromeTabsProbedProfiles` | {'int': 5694} |
| `chromeUtilityPssKb` | {'int': 5694} |
| `desktopPssKb` | {'int': 5694} |
| `hostPssKb` | {'int': 5694} |
| `kind` | {'str': 5694} |
| `memAvailableKb` | {'int': 5694} |
| `memTotalKb` | {'int': 5694} |
| `otherPssKb` | {'int': 5694} |
| `processes` | {'int': 5694} |
| `pssFallbackProcesses` | {'int': 5694} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
