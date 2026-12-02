# sandbox_telemetry_parse — 2026-12-02 11:04:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2745060 lines=6076
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6066 |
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
| `chromeBrowserPssKb` | {'int': 6066} |
| `chromeGpuPssKb` | {'int': 6066} |
| `chromeOtherPssKb` | {'int': 6066} |
| `chromeProcesses` | {'int': 6066} |
| `chromeProfiles` | {'int': 6066} |
| `chromeRendererMaxPssKb` | {'int': 6066} |
| `chromeRendererPssKb` | {'int': 6066} |
| `chromeRenderers` | {'int': 6066} |
| `chromeTabs` | {'int': 6066} |
| `chromeTabsProbedProfiles` | {'int': 6066} |
| `chromeUtilityPssKb` | {'int': 6066} |
| `desktopPssKb` | {'int': 6066} |
| `hostPssKb` | {'int': 6066} |
| `kind` | {'str': 6066} |
| `memAvailableKb` | {'int': 6066} |
| `memTotalKb` | {'int': 6066} |
| `otherPssKb` | {'int': 6066} |
| `processes` | {'int': 6066} |
| `pssFallbackProcesses` | {'int': 6066} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
