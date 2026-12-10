# sandbox_telemetry_parse — 2026-12-10 07:23:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3604269 lines=7980
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7964 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7964} |
| `chromeGpuPssKb` | {'int': 7964} |
| `chromeOtherPssKb` | {'int': 7964} |
| `chromeProcesses` | {'int': 7964} |
| `chromeProfiles` | {'int': 7964} |
| `chromeRendererMaxPssKb` | {'int': 7964} |
| `chromeRendererPssKb` | {'int': 7964} |
| `chromeRenderers` | {'int': 7964} |
| `chromeTabs` | {'int': 7964} |
| `chromeTabsProbedProfiles` | {'int': 7964} |
| `chromeUtilityPssKb` | {'int': 7964} |
| `desktopPssKb` | {'int': 7964} |
| `hostPssKb` | {'int': 7964} |
| `kind` | {'str': 7964} |
| `memAvailableKb` | {'int': 7964} |
| `memTotalKb` | {'int': 7964} |
| `otherPssKb` | {'int': 7964} |
| `processes` | {'int': 7964} |
| `pssFallbackProcesses` | {'int': 7964} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
