# sandbox_telemetry_parse — 2026-12-10 04:04:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3532323 lines=7821
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7805 |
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
| `chromeBrowserPssKb` | {'int': 7805} |
| `chromeGpuPssKb` | {'int': 7805} |
| `chromeOtherPssKb` | {'int': 7805} |
| `chromeProcesses` | {'int': 7805} |
| `chromeProfiles` | {'int': 7805} |
| `chromeRendererMaxPssKb` | {'int': 7805} |
| `chromeRendererPssKb` | {'int': 7805} |
| `chromeRenderers` | {'int': 7805} |
| `chromeTabs` | {'int': 7805} |
| `chromeTabsProbedProfiles` | {'int': 7805} |
| `chromeUtilityPssKb` | {'int': 7805} |
| `desktopPssKb` | {'int': 7805} |
| `hostPssKb` | {'int': 7805} |
| `kind` | {'str': 7805} |
| `memAvailableKb` | {'int': 7805} |
| `memTotalKb` | {'int': 7805} |
| `otherPssKb` | {'int': 7805} |
| `processes` | {'int': 7805} |
| `pssFallbackProcesses` | {'int': 7805} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
