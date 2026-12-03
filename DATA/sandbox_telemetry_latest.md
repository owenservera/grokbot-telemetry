# sandbox_telemetry_parse — 2026-12-03 13:53:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=448105 lines=999
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 989 |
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
| `chromeBrowserPssKb` | {'int': 989} |
| `chromeGpuPssKb` | {'int': 989} |
| `chromeOtherPssKb` | {'int': 989} |
| `chromeProcesses` | {'int': 989} |
| `chromeProfiles` | {'int': 989} |
| `chromeRendererMaxPssKb` | {'int': 989} |
| `chromeRendererPssKb` | {'int': 989} |
| `chromeRenderers` | {'int': 989} |
| `chromeTabs` | {'int': 989} |
| `chromeTabsProbedProfiles` | {'int': 989} |
| `chromeUtilityPssKb` | {'int': 989} |
| `desktopPssKb` | {'int': 989} |
| `hostPssKb` | {'int': 989} |
| `kind` | {'str': 989} |
| `memAvailableKb` | {'int': 989} |
| `memTotalKb` | {'int': 989} |
| `otherPssKb` | {'int': 989} |
| `processes` | {'int': 989} |
| `pssFallbackProcesses` | {'int': 989} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
