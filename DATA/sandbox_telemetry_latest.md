# sandbox_telemetry_parse — 2026-12-02 04:12:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2606684 lines=5770
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5760 |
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
| `chromeBrowserPssKb` | {'int': 5760} |
| `chromeGpuPssKb` | {'int': 5760} |
| `chromeOtherPssKb` | {'int': 5760} |
| `chromeProcesses` | {'int': 5760} |
| `chromeProfiles` | {'int': 5760} |
| `chromeRendererMaxPssKb` | {'int': 5760} |
| `chromeRendererPssKb` | {'int': 5760} |
| `chromeRenderers` | {'int': 5760} |
| `chromeTabs` | {'int': 5760} |
| `chromeTabsProbedProfiles` | {'int': 5760} |
| `chromeUtilityPssKb` | {'int': 5760} |
| `desktopPssKb` | {'int': 5760} |
| `hostPssKb` | {'int': 5760} |
| `kind` | {'str': 5760} |
| `memAvailableKb` | {'int': 5760} |
| `memTotalKb` | {'int': 5760} |
| `otherPssKb` | {'int': 5760} |
| `processes` | {'int': 5760} |
| `pssFallbackProcesses` | {'int': 5760} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
