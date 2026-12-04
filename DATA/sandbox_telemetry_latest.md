# sandbox_telemetry_parse — 2026-12-04 14:38:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=924052 lines=2053
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2041 |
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
| `chromeBrowserPssKb` | {'int': 2041} |
| `chromeGpuPssKb` | {'int': 2041} |
| `chromeOtherPssKb` | {'int': 2041} |
| `chromeProcesses` | {'int': 2041} |
| `chromeProfiles` | {'int': 2041} |
| `chromeRendererMaxPssKb` | {'int': 2041} |
| `chromeRendererPssKb` | {'int': 2041} |
| `chromeRenderers` | {'int': 2041} |
| `chromeTabs` | {'int': 2041} |
| `chromeTabsProbedProfiles` | {'int': 2041} |
| `chromeUtilityPssKb` | {'int': 2041} |
| `desktopPssKb` | {'int': 2041} |
| `hostPssKb` | {'int': 2041} |
| `kind` | {'str': 2041} |
| `memAvailableKb` | {'int': 2041} |
| `memTotalKb` | {'int': 2041} |
| `otherPssKb` | {'int': 2041} |
| `processes` | {'int': 2041} |
| `pssFallbackProcesses` | {'int': 2041} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
