# sandbox_telemetry_parse — 2026-12-10 03:58:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3529611 lines=7815
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7799 |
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
| `chromeBrowserPssKb` | {'int': 7799} |
| `chromeGpuPssKb` | {'int': 7799} |
| `chromeOtherPssKb` | {'int': 7799} |
| `chromeProcesses` | {'int': 7799} |
| `chromeProfiles` | {'int': 7799} |
| `chromeRendererMaxPssKb` | {'int': 7799} |
| `chromeRendererPssKb` | {'int': 7799} |
| `chromeRenderers` | {'int': 7799} |
| `chromeTabs` | {'int': 7799} |
| `chromeTabsProbedProfiles` | {'int': 7799} |
| `chromeUtilityPssKb` | {'int': 7799} |
| `desktopPssKb` | {'int': 7799} |
| `hostPssKb` | {'int': 7799} |
| `kind` | {'str': 7799} |
| `memAvailableKb` | {'int': 7799} |
| `memTotalKb` | {'int': 7799} |
| `otherPssKb` | {'int': 7799} |
| `processes` | {'int': 7799} |
| `pssFallbackProcesses` | {'int': 7799} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
