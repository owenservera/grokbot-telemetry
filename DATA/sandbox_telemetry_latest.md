# sandbox_telemetry_parse — 2026-12-02 21:25:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=124729 lines=284
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 274 |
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
| `chromeBrowserPssKb` | {'int': 274} |
| `chromeGpuPssKb` | {'int': 274} |
| `chromeOtherPssKb` | {'int': 274} |
| `chromeProcesses` | {'int': 274} |
| `chromeProfiles` | {'int': 274} |
| `chromeRendererMaxPssKb` | {'int': 274} |
| `chromeRendererPssKb` | {'int': 274} |
| `chromeRenderers` | {'int': 274} |
| `chromeTabs` | {'int': 274} |
| `chromeTabsProbedProfiles` | {'int': 274} |
| `chromeUtilityPssKb` | {'int': 274} |
| `desktopPssKb` | {'int': 274} |
| `hostPssKb` | {'int': 274} |
| `kind` | {'str': 274} |
| `memAvailableKb` | {'int': 274} |
| `memTotalKb` | {'int': 274} |
| `otherPssKb` | {'int': 274} |
| `processes` | {'int': 274} |
| `pssFallbackProcesses` | {'int': 274} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
