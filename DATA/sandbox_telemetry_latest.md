# sandbox_telemetry_parse — 2026-12-02 02:21:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2569161 lines=5687
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5677 |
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
| `chromeBrowserPssKb` | {'int': 5677} |
| `chromeGpuPssKb` | {'int': 5677} |
| `chromeOtherPssKb` | {'int': 5677} |
| `chromeProcesses` | {'int': 5677} |
| `chromeProfiles` | {'int': 5677} |
| `chromeRendererMaxPssKb` | {'int': 5677} |
| `chromeRendererPssKb` | {'int': 5677} |
| `chromeRenderers` | {'int': 5677} |
| `chromeTabs` | {'int': 5677} |
| `chromeTabsProbedProfiles` | {'int': 5677} |
| `chromeUtilityPssKb` | {'int': 5677} |
| `desktopPssKb` | {'int': 5677} |
| `hostPssKb` | {'int': 5677} |
| `kind` | {'str': 5677} |
| `memAvailableKb` | {'int': 5677} |
| `memTotalKb` | {'int': 5677} |
| `otherPssKb` | {'int': 5677} |
| `processes` | {'int': 5677} |
| `pssFallbackProcesses` | {'int': 5677} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
