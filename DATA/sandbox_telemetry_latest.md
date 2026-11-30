# sandbox_telemetry_parse — 2026-11-30 07:07:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1752610 lines=3880
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3872 |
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
| `chromeBrowserPssKb` | {'int': 3872} |
| `chromeGpuPssKb` | {'int': 3872} |
| `chromeOtherPssKb` | {'int': 3872} |
| `chromeProcesses` | {'int': 3872} |
| `chromeProfiles` | {'int': 3872} |
| `chromeRendererMaxPssKb` | {'int': 3872} |
| `chromeRendererPssKb` | {'int': 3872} |
| `chromeRenderers` | {'int': 3872} |
| `chromeTabs` | {'int': 3872} |
| `chromeTabsProbedProfiles` | {'int': 3872} |
| `chromeUtilityPssKb` | {'int': 3872} |
| `desktopPssKb` | {'int': 3872} |
| `hostPssKb` | {'int': 3872} |
| `kind` | {'str': 3872} |
| `memAvailableKb` | {'int': 3872} |
| `memTotalKb` | {'int': 3872} |
| `otherPssKb` | {'int': 3872} |
| `processes` | {'int': 3872} |
| `pssFallbackProcesses` | {'int': 3872} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
