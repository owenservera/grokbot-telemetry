# sandbox_telemetry_parse — 2026-12-01 22:47:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2500418 lines=5535
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5525 |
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
| `chromeBrowserPssKb` | {'int': 5525} |
| `chromeGpuPssKb` | {'int': 5525} |
| `chromeOtherPssKb` | {'int': 5525} |
| `chromeProcesses` | {'int': 5525} |
| `chromeProfiles` | {'int': 5525} |
| `chromeRendererMaxPssKb` | {'int': 5525} |
| `chromeRendererPssKb` | {'int': 5525} |
| `chromeRenderers` | {'int': 5525} |
| `chromeTabs` | {'int': 5525} |
| `chromeTabsProbedProfiles` | {'int': 5525} |
| `chromeUtilityPssKb` | {'int': 5525} |
| `desktopPssKb` | {'int': 5525} |
| `hostPssKb` | {'int': 5525} |
| `kind` | {'str': 5525} |
| `memAvailableKb` | {'int': 5525} |
| `memTotalKb` | {'int': 5525} |
| `otherPssKb` | {'int': 5525} |
| `processes` | {'int': 5525} |
| `pssFallbackProcesses` | {'int': 5525} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
