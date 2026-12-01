# sandbox_telemetry_parse — 2026-12-01 11:15:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2290429 lines=5069
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5061 |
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
| `chromeBrowserPssKb` | {'int': 5061} |
| `chromeGpuPssKb` | {'int': 5061} |
| `chromeOtherPssKb` | {'int': 5061} |
| `chromeProcesses` | {'int': 5061} |
| `chromeProfiles` | {'int': 5061} |
| `chromeRendererMaxPssKb` | {'int': 5061} |
| `chromeRendererPssKb` | {'int': 5061} |
| `chromeRenderers` | {'int': 5061} |
| `chromeTabs` | {'int': 5061} |
| `chromeTabsProbedProfiles` | {'int': 5061} |
| `chromeUtilityPssKb` | {'int': 5061} |
| `desktopPssKb` | {'int': 5061} |
| `hostPssKb` | {'int': 5061} |
| `kind` | {'str': 5061} |
| `memAvailableKb` | {'int': 5061} |
| `memTotalKb` | {'int': 5061} |
| `otherPssKb` | {'int': 5061} |
| `processes` | {'int': 5061} |
| `pssFallbackProcesses` | {'int': 5061} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
