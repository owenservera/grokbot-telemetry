# sandbox_telemetry_parse — 2026-12-01 01:44:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2112263 lines=4675
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4667 |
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
| `chromeBrowserPssKb` | {'int': 4667} |
| `chromeGpuPssKb` | {'int': 4667} |
| `chromeOtherPssKb` | {'int': 4667} |
| `chromeProcesses` | {'int': 4667} |
| `chromeProfiles` | {'int': 4667} |
| `chromeRendererMaxPssKb` | {'int': 4667} |
| `chromeRendererPssKb` | {'int': 4667} |
| `chromeRenderers` | {'int': 4667} |
| `chromeTabs` | {'int': 4667} |
| `chromeTabsProbedProfiles` | {'int': 4667} |
| `chromeUtilityPssKb` | {'int': 4667} |
| `desktopPssKb` | {'int': 4667} |
| `hostPssKb` | {'int': 4667} |
| `kind` | {'str': 4667} |
| `memAvailableKb` | {'int': 4667} |
| `memTotalKb` | {'int': 4667} |
| `otherPssKb` | {'int': 4667} |
| `processes` | {'int': 4667} |
| `pssFallbackProcesses` | {'int': 4667} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
