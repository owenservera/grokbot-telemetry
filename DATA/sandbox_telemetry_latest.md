# sandbox_telemetry_parse — 2026-12-08 06:09:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2622242 lines=5806
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5794 |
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
| `chromeBrowserPssKb` | {'int': 5794} |
| `chromeGpuPssKb` | {'int': 5794} |
| `chromeOtherPssKb` | {'int': 5794} |
| `chromeProcesses` | {'int': 5794} |
| `chromeProfiles` | {'int': 5794} |
| `chromeRendererMaxPssKb` | {'int': 5794} |
| `chromeRendererPssKb` | {'int': 5794} |
| `chromeRenderers` | {'int': 5794} |
| `chromeTabs` | {'int': 5794} |
| `chromeTabsProbedProfiles` | {'int': 5794} |
| `chromeUtilityPssKb` | {'int': 5794} |
| `desktopPssKb` | {'int': 5794} |
| `hostPssKb` | {'int': 5794} |
| `kind` | {'str': 5794} |
| `memAvailableKb` | {'int': 5794} |
| `memTotalKb` | {'int': 5794} |
| `otherPssKb` | {'int': 5794} |
| `processes` | {'int': 5794} |
| `pssFallbackProcesses` | {'int': 5794} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
