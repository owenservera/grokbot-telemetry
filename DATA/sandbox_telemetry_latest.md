# sandbox_telemetry_parse — 2026-12-02 00:14:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2531191 lines=5603
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5593 |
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
| `chromeBrowserPssKb` | {'int': 5593} |
| `chromeGpuPssKb` | {'int': 5593} |
| `chromeOtherPssKb` | {'int': 5593} |
| `chromeProcesses` | {'int': 5593} |
| `chromeProfiles` | {'int': 5593} |
| `chromeRendererMaxPssKb` | {'int': 5593} |
| `chromeRendererPssKb` | {'int': 5593} |
| `chromeRenderers` | {'int': 5593} |
| `chromeTabs` | {'int': 5593} |
| `chromeTabsProbedProfiles` | {'int': 5593} |
| `chromeUtilityPssKb` | {'int': 5593} |
| `desktopPssKb` | {'int': 5593} |
| `hostPssKb` | {'int': 5593} |
| `kind` | {'str': 5593} |
| `memAvailableKb` | {'int': 5593} |
| `memTotalKb` | {'int': 5593} |
| `otherPssKb` | {'int': 5593} |
| `processes` | {'int': 5593} |
| `pssFallbackProcesses` | {'int': 5593} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
