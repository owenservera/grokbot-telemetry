# sandbox_telemetry_parse — 2026-12-01 13:54:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2341069 lines=5181
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5173 |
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
| `chromeBrowserPssKb` | {'int': 5173} |
| `chromeGpuPssKb` | {'int': 5173} |
| `chromeOtherPssKb` | {'int': 5173} |
| `chromeProcesses` | {'int': 5173} |
| `chromeProfiles` | {'int': 5173} |
| `chromeRendererMaxPssKb` | {'int': 5173} |
| `chromeRendererPssKb` | {'int': 5173} |
| `chromeRenderers` | {'int': 5173} |
| `chromeTabs` | {'int': 5173} |
| `chromeTabsProbedProfiles` | {'int': 5173} |
| `chromeUtilityPssKb` | {'int': 5173} |
| `desktopPssKb` | {'int': 5173} |
| `hostPssKb` | {'int': 5173} |
| `kind` | {'str': 5173} |
| `memAvailableKb` | {'int': 5173} |
| `memTotalKb` | {'int': 5173} |
| `otherPssKb` | {'int': 5173} |
| `processes` | {'int': 5173} |
| `pssFallbackProcesses` | {'int': 5173} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
