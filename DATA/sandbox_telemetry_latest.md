# sandbox_telemetry_parse — 2026-12-10 03:37:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3523283 lines=7801
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7785 |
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
| `chromeBrowserPssKb` | {'int': 7785} |
| `chromeGpuPssKb` | {'int': 7785} |
| `chromeOtherPssKb` | {'int': 7785} |
| `chromeProcesses` | {'int': 7785} |
| `chromeProfiles` | {'int': 7785} |
| `chromeRendererMaxPssKb` | {'int': 7785} |
| `chromeRendererPssKb` | {'int': 7785} |
| `chromeRenderers` | {'int': 7785} |
| `chromeTabs` | {'int': 7785} |
| `chromeTabsProbedProfiles` | {'int': 7785} |
| `chromeUtilityPssKb` | {'int': 7785} |
| `desktopPssKb` | {'int': 7785} |
| `hostPssKb` | {'int': 7785} |
| `kind` | {'str': 7785} |
| `memAvailableKb` | {'int': 7785} |
| `memTotalKb` | {'int': 7785} |
| `otherPssKb` | {'int': 7785} |
| `processes` | {'int': 7785} |
| `pssFallbackProcesses` | {'int': 7785} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
