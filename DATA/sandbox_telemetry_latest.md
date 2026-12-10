# sandbox_telemetry_parse — 2026-12-10 03:21:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3516500 lines=7786
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7770 |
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
| `chromeBrowserPssKb` | {'int': 7770} |
| `chromeGpuPssKb` | {'int': 7770} |
| `chromeOtherPssKb` | {'int': 7770} |
| `chromeProcesses` | {'int': 7770} |
| `chromeProfiles` | {'int': 7770} |
| `chromeRendererMaxPssKb` | {'int': 7770} |
| `chromeRendererPssKb` | {'int': 7770} |
| `chromeRenderers` | {'int': 7770} |
| `chromeTabs` | {'int': 7770} |
| `chromeTabsProbedProfiles` | {'int': 7770} |
| `chromeUtilityPssKb` | {'int': 7770} |
| `desktopPssKb` | {'int': 7770} |
| `hostPssKb` | {'int': 7770} |
| `kind` | {'str': 7770} |
| `memAvailableKb` | {'int': 7770} |
| `memTotalKb` | {'int': 7770} |
| `otherPssKb` | {'int': 7770} |
| `processes` | {'int': 7770} |
| `pssFallbackProcesses` | {'int': 7770} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
