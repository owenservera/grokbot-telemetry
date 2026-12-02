# sandbox_telemetry_parse — 2026-12-02 03:21:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2590410 lines=5734
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5724 |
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
| `chromeBrowserPssKb` | {'int': 5724} |
| `chromeGpuPssKb` | {'int': 5724} |
| `chromeOtherPssKb` | {'int': 5724} |
| `chromeProcesses` | {'int': 5724} |
| `chromeProfiles` | {'int': 5724} |
| `chromeRendererMaxPssKb` | {'int': 5724} |
| `chromeRendererPssKb` | {'int': 5724} |
| `chromeRenderers` | {'int': 5724} |
| `chromeTabs` | {'int': 5724} |
| `chromeTabsProbedProfiles` | {'int': 5724} |
| `chromeUtilityPssKb` | {'int': 5724} |
| `desktopPssKb` | {'int': 5724} |
| `hostPssKb` | {'int': 5724} |
| `kind` | {'str': 5724} |
| `memAvailableKb` | {'int': 5724} |
| `memTotalKb` | {'int': 5724} |
| `otherPssKb` | {'int': 5724} |
| `processes` | {'int': 5724} |
| `pssFallbackProcesses` | {'int': 5724} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
