# sandbox_telemetry_parse — 2026-12-10 11:04:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3677639 lines=8142
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8126 |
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
| `chromeBrowserPssKb` | {'int': 8126} |
| `chromeGpuPssKb` | {'int': 8126} |
| `chromeOtherPssKb` | {'int': 8126} |
| `chromeProcesses` | {'int': 8126} |
| `chromeProfiles` | {'int': 8126} |
| `chromeRendererMaxPssKb` | {'int': 8126} |
| `chromeRendererPssKb` | {'int': 8126} |
| `chromeRenderers` | {'int': 8126} |
| `chromeTabs` | {'int': 8126} |
| `chromeTabsProbedProfiles` | {'int': 8126} |
| `chromeUtilityPssKb` | {'int': 8126} |
| `desktopPssKb` | {'int': 8126} |
| `hostPssKb` | {'int': 8126} |
| `kind` | {'str': 8126} |
| `memAvailableKb` | {'int': 8126} |
| `memTotalKb` | {'int': 8126} |
| `otherPssKb` | {'int': 8126} |
| `processes` | {'int': 8126} |
| `pssFallbackProcesses` | {'int': 8126} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
