# sandbox_telemetry_parse — 2026-12-02 02:43:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2578658 lines=5708
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5698 |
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
| `chromeBrowserPssKb` | {'int': 5698} |
| `chromeGpuPssKb` | {'int': 5698} |
| `chromeOtherPssKb` | {'int': 5698} |
| `chromeProcesses` | {'int': 5698} |
| `chromeProfiles` | {'int': 5698} |
| `chromeRendererMaxPssKb` | {'int': 5698} |
| `chromeRendererPssKb` | {'int': 5698} |
| `chromeRenderers` | {'int': 5698} |
| `chromeTabs` | {'int': 5698} |
| `chromeTabsProbedProfiles` | {'int': 5698} |
| `chromeUtilityPssKb` | {'int': 5698} |
| `desktopPssKb` | {'int': 5698} |
| `hostPssKb` | {'int': 5698} |
| `kind` | {'str': 5698} |
| `memAvailableKb` | {'int': 5698} |
| `memTotalKb` | {'int': 5698} |
| `otherPssKb` | {'int': 5698} |
| `processes` | {'int': 5698} |
| `pssFallbackProcesses` | {'int': 5698} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
