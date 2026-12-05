# sandbox_telemetry_parse — 2026-12-06 00:12:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1534969 lines=3404
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3392 |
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
| `chromeBrowserPssKb` | {'int': 3392} |
| `chromeGpuPssKb` | {'int': 3392} |
| `chromeOtherPssKb` | {'int': 3392} |
| `chromeProcesses` | {'int': 3392} |
| `chromeProfiles` | {'int': 3392} |
| `chromeRendererMaxPssKb` | {'int': 3392} |
| `chromeRendererPssKb` | {'int': 3392} |
| `chromeRenderers` | {'int': 3392} |
| `chromeTabs` | {'int': 3392} |
| `chromeTabsProbedProfiles` | {'int': 3392} |
| `chromeUtilityPssKb` | {'int': 3392} |
| `desktopPssKb` | {'int': 3392} |
| `hostPssKb` | {'int': 3392} |
| `kind` | {'str': 3392} |
| `memAvailableKb` | {'int': 3392} |
| `memTotalKb` | {'int': 3392} |
| `otherPssKb` | {'int': 3392} |
| `processes` | {'int': 3392} |
| `pssFallbackProcesses` | {'int': 3392} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
