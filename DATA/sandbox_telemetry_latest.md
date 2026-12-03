# sandbox_telemetry_parse — 2026-12-03 08:48:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=346351 lines=774
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 764 |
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
| `chromeBrowserPssKb` | {'int': 764} |
| `chromeGpuPssKb` | {'int': 764} |
| `chromeOtherPssKb` | {'int': 764} |
| `chromeProcesses` | {'int': 764} |
| `chromeProfiles` | {'int': 764} |
| `chromeRendererMaxPssKb` | {'int': 764} |
| `chromeRendererPssKb` | {'int': 764} |
| `chromeRenderers` | {'int': 764} |
| `chromeTabs` | {'int': 764} |
| `chromeTabsProbedProfiles` | {'int': 764} |
| `chromeUtilityPssKb` | {'int': 764} |
| `desktopPssKb` | {'int': 764} |
| `hostPssKb` | {'int': 764} |
| `kind` | {'str': 764} |
| `memAvailableKb` | {'int': 764} |
| `memTotalKb` | {'int': 764} |
| `otherPssKb` | {'int': 764} |
| `processes` | {'int': 764} |
| `pssFallbackProcesses` | {'int': 764} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
