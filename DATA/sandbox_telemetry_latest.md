# sandbox_telemetry_parse — 2026-12-10 05:42:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3568056 lines=7900
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7884 |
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
| `chromeBrowserPssKb` | {'int': 7884} |
| `chromeGpuPssKb` | {'int': 7884} |
| `chromeOtherPssKb` | {'int': 7884} |
| `chromeProcesses` | {'int': 7884} |
| `chromeProfiles` | {'int': 7884} |
| `chromeRendererMaxPssKb` | {'int': 7884} |
| `chromeRendererPssKb` | {'int': 7884} |
| `chromeRenderers` | {'int': 7884} |
| `chromeTabs` | {'int': 7884} |
| `chromeTabsProbedProfiles` | {'int': 7884} |
| `chromeUtilityPssKb` | {'int': 7884} |
| `desktopPssKb` | {'int': 7884} |
| `hostPssKb` | {'int': 7884} |
| `kind` | {'str': 7884} |
| `memAvailableKb` | {'int': 7884} |
| `memTotalKb` | {'int': 7884} |
| `otherPssKb` | {'int': 7884} |
| `processes` | {'int': 7884} |
| `pssFallbackProcesses` | {'int': 7884} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
