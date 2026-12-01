# sandbox_telemetry_parse — 2026-12-02 00:54:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2542491 lines=5628
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5618 |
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
| `chromeBrowserPssKb` | {'int': 5618} |
| `chromeGpuPssKb` | {'int': 5618} |
| `chromeOtherPssKb` | {'int': 5618} |
| `chromeProcesses` | {'int': 5618} |
| `chromeProfiles` | {'int': 5618} |
| `chromeRendererMaxPssKb` | {'int': 5618} |
| `chromeRendererPssKb` | {'int': 5618} |
| `chromeRenderers` | {'int': 5618} |
| `chromeTabs` | {'int': 5618} |
| `chromeTabsProbedProfiles` | {'int': 5618} |
| `chromeUtilityPssKb` | {'int': 5618} |
| `desktopPssKb` | {'int': 5618} |
| `hostPssKb` | {'int': 5618} |
| `kind` | {'str': 5618} |
| `memAvailableKb` | {'int': 5618} |
| `memTotalKb` | {'int': 5618} |
| `otherPssKb` | {'int': 5618} |
| `processes` | {'int': 5618} |
| `pssFallbackProcesses` | {'int': 5618} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
