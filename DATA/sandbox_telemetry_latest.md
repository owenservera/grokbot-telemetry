# sandbox_telemetry_parse — 2026-12-01 16:33:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2393240 lines=5298
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5288 |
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
| `chromeBrowserPssKb` | {'int': 5288} |
| `chromeGpuPssKb` | {'int': 5288} |
| `chromeOtherPssKb` | {'int': 5288} |
| `chromeProcesses` | {'int': 5288} |
| `chromeProfiles` | {'int': 5288} |
| `chromeRendererMaxPssKb` | {'int': 5288} |
| `chromeRendererPssKb` | {'int': 5288} |
| `chromeRenderers` | {'int': 5288} |
| `chromeTabs` | {'int': 5288} |
| `chromeTabsProbedProfiles` | {'int': 5288} |
| `chromeUtilityPssKb` | {'int': 5288} |
| `desktopPssKb` | {'int': 5288} |
| `hostPssKb` | {'int': 5288} |
| `kind` | {'str': 5288} |
| `memAvailableKb` | {'int': 5288} |
| `memTotalKb` | {'int': 5288} |
| `otherPssKb` | {'int': 5288} |
| `processes` | {'int': 5288} |
| `pssFallbackProcesses` | {'int': 5288} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
