# sandbox_telemetry_parse — 2026-12-02 15:04:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2822411 lines=6247
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6237 |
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
| `chromeBrowserPssKb` | {'int': 6237} |
| `chromeGpuPssKb` | {'int': 6237} |
| `chromeOtherPssKb` | {'int': 6237} |
| `chromeProcesses` | {'int': 6237} |
| `chromeProfiles` | {'int': 6237} |
| `chromeRendererMaxPssKb` | {'int': 6237} |
| `chromeRendererPssKb` | {'int': 6237} |
| `chromeRenderers` | {'int': 6237} |
| `chromeTabs` | {'int': 6237} |
| `chromeTabsProbedProfiles` | {'int': 6237} |
| `chromeUtilityPssKb` | {'int': 6237} |
| `desktopPssKb` | {'int': 6237} |
| `hostPssKb` | {'int': 6237} |
| `kind` | {'str': 6237} |
| `memAvailableKb` | {'int': 6237} |
| `memTotalKb` | {'int': 6237} |
| `otherPssKb` | {'int': 6237} |
| `processes` | {'int': 6237} |
| `pssFallbackProcesses` | {'int': 6237} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
