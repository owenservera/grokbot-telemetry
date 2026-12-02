# sandbox_telemetry_parse — 2026-12-02 06:03:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2643765 lines=5852
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5842 |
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
| `chromeBrowserPssKb` | {'int': 5842} |
| `chromeGpuPssKb` | {'int': 5842} |
| `chromeOtherPssKb` | {'int': 5842} |
| `chromeProcesses` | {'int': 5842} |
| `chromeProfiles` | {'int': 5842} |
| `chromeRendererMaxPssKb` | {'int': 5842} |
| `chromeRendererPssKb` | {'int': 5842} |
| `chromeRenderers` | {'int': 5842} |
| `chromeTabs` | {'int': 5842} |
| `chromeTabsProbedProfiles` | {'int': 5842} |
| `chromeUtilityPssKb` | {'int': 5842} |
| `desktopPssKb` | {'int': 5842} |
| `hostPssKb` | {'int': 5842} |
| `kind` | {'str': 5842} |
| `memAvailableKb` | {'int': 5842} |
| `memTotalKb` | {'int': 5842} |
| `otherPssKb` | {'int': 5842} |
| `processes` | {'int': 5842} |
| `pssFallbackProcesses` | {'int': 5842} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
