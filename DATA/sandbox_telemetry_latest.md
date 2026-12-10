# sandbox_telemetry_parse — 2026-12-10 03:32:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3521023 lines=7796
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7780 |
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
| `chromeBrowserPssKb` | {'int': 7780} |
| `chromeGpuPssKb` | {'int': 7780} |
| `chromeOtherPssKb` | {'int': 7780} |
| `chromeProcesses` | {'int': 7780} |
| `chromeProfiles` | {'int': 7780} |
| `chromeRendererMaxPssKb` | {'int': 7780} |
| `chromeRendererPssKb` | {'int': 7780} |
| `chromeRenderers` | {'int': 7780} |
| `chromeTabs` | {'int': 7780} |
| `chromeTabsProbedProfiles` | {'int': 7780} |
| `chromeUtilityPssKb` | {'int': 7780} |
| `desktopPssKb` | {'int': 7780} |
| `hostPssKb` | {'int': 7780} |
| `kind` | {'str': 7780} |
| `memAvailableKb` | {'int': 7780} |
| `memTotalKb` | {'int': 7780} |
| `otherPssKb` | {'int': 7780} |
| `processes` | {'int': 7780} |
| `pssFallbackProcesses` | {'int': 7780} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
