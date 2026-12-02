# sandbox_telemetry_parse — 2026-12-02 02:02:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2563737 lines=5675
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5665 |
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
| `chromeBrowserPssKb` | {'int': 5665} |
| `chromeGpuPssKb` | {'int': 5665} |
| `chromeOtherPssKb` | {'int': 5665} |
| `chromeProcesses` | {'int': 5665} |
| `chromeProfiles` | {'int': 5665} |
| `chromeRendererMaxPssKb` | {'int': 5665} |
| `chromeRendererPssKb` | {'int': 5665} |
| `chromeRenderers` | {'int': 5665} |
| `chromeTabs` | {'int': 5665} |
| `chromeTabsProbedProfiles` | {'int': 5665} |
| `chromeUtilityPssKb` | {'int': 5665} |
| `desktopPssKb` | {'int': 5665} |
| `hostPssKb` | {'int': 5665} |
| `kind` | {'str': 5665} |
| `memAvailableKb` | {'int': 5665} |
| `memTotalKb` | {'int': 5665} |
| `otherPssKb` | {'int': 5665} |
| `processes` | {'int': 5665} |
| `pssFallbackProcesses` | {'int': 5665} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
