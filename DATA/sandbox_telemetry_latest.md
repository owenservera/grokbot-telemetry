# sandbox_telemetry_parse — 2026-12-06 16:15:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1837570 lines=4073
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4061 |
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
| `chromeBrowserPssKb` | {'int': 4061} |
| `chromeGpuPssKb` | {'int': 4061} |
| `chromeOtherPssKb` | {'int': 4061} |
| `chromeProcesses` | {'int': 4061} |
| `chromeProfiles` | {'int': 4061} |
| `chromeRendererMaxPssKb` | {'int': 4061} |
| `chromeRendererPssKb` | {'int': 4061} |
| `chromeRenderers` | {'int': 4061} |
| `chromeTabs` | {'int': 4061} |
| `chromeTabsProbedProfiles` | {'int': 4061} |
| `chromeUtilityPssKb` | {'int': 4061} |
| `desktopPssKb` | {'int': 4061} |
| `hostPssKb` | {'int': 4061} |
| `kind` | {'str': 4061} |
| `memAvailableKb` | {'int': 4061} |
| `memTotalKb` | {'int': 4061} |
| `otherPssKb` | {'int': 4061} |
| `processes` | {'int': 4061} |
| `pssFallbackProcesses` | {'int': 4061} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
