# sandbox_telemetry_parse — 2026-12-08 09:09:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2685107 lines=5945
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5933 |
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
| `chromeBrowserPssKb` | {'int': 5933} |
| `chromeGpuPssKb` | {'int': 5933} |
| `chromeOtherPssKb` | {'int': 5933} |
| `chromeProcesses` | {'int': 5933} |
| `chromeProfiles` | {'int': 5933} |
| `chromeRendererMaxPssKb` | {'int': 5933} |
| `chromeRendererPssKb` | {'int': 5933} |
| `chromeRenderers` | {'int': 5933} |
| `chromeTabs` | {'int': 5933} |
| `chromeTabsProbedProfiles` | {'int': 5933} |
| `chromeUtilityPssKb` | {'int': 5933} |
| `desktopPssKb` | {'int': 5933} |
| `hostPssKb` | {'int': 5933} |
| `kind` | {'str': 5933} |
| `memAvailableKb` | {'int': 5933} |
| `memTotalKb` | {'int': 5933} |
| `otherPssKb` | {'int': 5933} |
| `processes` | {'int': 5933} |
| `pssFallbackProcesses` | {'int': 5933} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
