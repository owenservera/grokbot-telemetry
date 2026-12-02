# sandbox_telemetry_parse — 2026-12-02 14:37:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2809727 lines=6219
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6209 |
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
| `chromeBrowserPssKb` | {'int': 6209} |
| `chromeGpuPssKb` | {'int': 6209} |
| `chromeOtherPssKb` | {'int': 6209} |
| `chromeProcesses` | {'int': 6209} |
| `chromeProfiles` | {'int': 6209} |
| `chromeRendererMaxPssKb` | {'int': 6209} |
| `chromeRendererPssKb` | {'int': 6209} |
| `chromeRenderers` | {'int': 6209} |
| `chromeTabs` | {'int': 6209} |
| `chromeTabsProbedProfiles` | {'int': 6209} |
| `chromeUtilityPssKb` | {'int': 6209} |
| `desktopPssKb` | {'int': 6209} |
| `hostPssKb` | {'int': 6209} |
| `kind` | {'str': 6209} |
| `memAvailableKb` | {'int': 6209} |
| `memTotalKb` | {'int': 6209} |
| `otherPssKb` | {'int': 6209} |
| `processes` | {'int': 6209} |
| `pssFallbackProcesses` | {'int': 6209} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
