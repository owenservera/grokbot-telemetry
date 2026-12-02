# sandbox_telemetry_parse — 2026-12-02 08:06:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2683110 lines=5939
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5929 |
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
| `chromeBrowserPssKb` | {'int': 5929} |
| `chromeGpuPssKb` | {'int': 5929} |
| `chromeOtherPssKb` | {'int': 5929} |
| `chromeProcesses` | {'int': 5929} |
| `chromeProfiles` | {'int': 5929} |
| `chromeRendererMaxPssKb` | {'int': 5929} |
| `chromeRendererPssKb` | {'int': 5929} |
| `chromeRenderers` | {'int': 5929} |
| `chromeTabs` | {'int': 5929} |
| `chromeTabsProbedProfiles` | {'int': 5929} |
| `chromeUtilityPssKb` | {'int': 5929} |
| `desktopPssKb` | {'int': 5929} |
| `hostPssKb` | {'int': 5929} |
| `kind` | {'str': 5929} |
| `memAvailableKb` | {'int': 5929} |
| `memTotalKb` | {'int': 5929} |
| `otherPssKb` | {'int': 5929} |
| `processes` | {'int': 5929} |
| `pssFallbackProcesses` | {'int': 5929} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
