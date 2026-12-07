# sandbox_telemetry_parse — 2026-12-07 19:06:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2387684 lines=5288
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5276 |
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
| `chromeBrowserPssKb` | {'int': 5276} |
| `chromeGpuPssKb` | {'int': 5276} |
| `chromeOtherPssKb` | {'int': 5276} |
| `chromeProcesses` | {'int': 5276} |
| `chromeProfiles` | {'int': 5276} |
| `chromeRendererMaxPssKb` | {'int': 5276} |
| `chromeRendererPssKb` | {'int': 5276} |
| `chromeRenderers` | {'int': 5276} |
| `chromeTabs` | {'int': 5276} |
| `chromeTabsProbedProfiles` | {'int': 5276} |
| `chromeUtilityPssKb` | {'int': 5276} |
| `desktopPssKb` | {'int': 5276} |
| `hostPssKb` | {'int': 5276} |
| `kind` | {'str': 5276} |
| `memAvailableKb` | {'int': 5276} |
| `memTotalKb` | {'int': 5276} |
| `otherPssKb` | {'int': 5276} |
| `processes` | {'int': 5276} |
| `pssFallbackProcesses` | {'int': 5276} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
