# sandbox_telemetry_parse — 2026-12-01 22:35:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2496350 lines=5526
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5516 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5516} |
| `chromeGpuPssKb` | {'int': 5516} |
| `chromeOtherPssKb` | {'int': 5516} |
| `chromeProcesses` | {'int': 5516} |
| `chromeProfiles` | {'int': 5516} |
| `chromeRendererMaxPssKb` | {'int': 5516} |
| `chromeRendererPssKb` | {'int': 5516} |
| `chromeRenderers` | {'int': 5516} |
| `chromeTabs` | {'int': 5516} |
| `chromeTabsProbedProfiles` | {'int': 5516} |
| `chromeUtilityPssKb` | {'int': 5516} |
| `desktopPssKb` | {'int': 5516} |
| `hostPssKb` | {'int': 5516} |
| `kind` | {'str': 5516} |
| `memAvailableKb` | {'int': 5516} |
| `memTotalKb` | {'int': 5516} |
| `otherPssKb` | {'int': 5516} |
| `processes` | {'int': 5516} |
| `pssFallbackProcesses` | {'int': 5516} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
