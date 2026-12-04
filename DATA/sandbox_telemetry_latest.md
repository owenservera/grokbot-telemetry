# sandbox_telemetry_parse — 2026-12-04 10:49:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=847618 lines=1884
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1872 |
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
| `chromeBrowserPssKb` | {'int': 1872} |
| `chromeGpuPssKb` | {'int': 1872} |
| `chromeOtherPssKb` | {'int': 1872} |
| `chromeProcesses` | {'int': 1872} |
| `chromeProfiles` | {'int': 1872} |
| `chromeRendererMaxPssKb` | {'int': 1872} |
| `chromeRendererPssKb` | {'int': 1872} |
| `chromeRenderers` | {'int': 1872} |
| `chromeTabs` | {'int': 1872} |
| `chromeTabsProbedProfiles` | {'int': 1872} |
| `chromeUtilityPssKb` | {'int': 1872} |
| `desktopPssKb` | {'int': 1872} |
| `hostPssKb` | {'int': 1872} |
| `kind` | {'str': 1872} |
| `memAvailableKb` | {'int': 1872} |
| `memTotalKb` | {'int': 1872} |
| `otherPssKb` | {'int': 1872} |
| `processes` | {'int': 1872} |
| `pssFallbackProcesses` | {'int': 1872} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
