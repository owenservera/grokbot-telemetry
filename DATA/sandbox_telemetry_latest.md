# sandbox_telemetry_parse — 2026-12-01 14:59:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2362781 lines=5229
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5221 |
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
| `chromeBrowserPssKb` | {'int': 5221} |
| `chromeGpuPssKb` | {'int': 5221} |
| `chromeOtherPssKb` | {'int': 5221} |
| `chromeProcesses` | {'int': 5221} |
| `chromeProfiles` | {'int': 5221} |
| `chromeRendererMaxPssKb` | {'int': 5221} |
| `chromeRendererPssKb` | {'int': 5221} |
| `chromeRenderers` | {'int': 5221} |
| `chromeTabs` | {'int': 5221} |
| `chromeTabsProbedProfiles` | {'int': 5221} |
| `chromeUtilityPssKb` | {'int': 5221} |
| `desktopPssKb` | {'int': 5221} |
| `hostPssKb` | {'int': 5221} |
| `kind` | {'str': 5221} |
| `memAvailableKb` | {'int': 5221} |
| `memTotalKb` | {'int': 5221} |
| `otherPssKb` | {'int': 5221} |
| `processes` | {'int': 5221} |
| `pssFallbackProcesses` | {'int': 5221} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
