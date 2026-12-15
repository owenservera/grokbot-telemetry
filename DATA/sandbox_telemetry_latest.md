# sandbox_telemetry_parse — 2026-12-15 18:33:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2848533 lines=6247
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2778 |
| `process_role_sample` | 2778 |
| `store_fuse_start` | 681 |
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
| `chromeBrowserPssKb` | {'int': 2778} |
| `chromeGpuPssKb` | {'int': 2778} |
| `chromeOtherPssKb` | {'int': 2778} |
| `chromeProcesses` | {'int': 2778} |
| `chromeProfiles` | {'int': 2778} |
| `chromeRendererMaxPssKb` | {'int': 2778} |
| `chromeRendererPssKb` | {'int': 2778} |
| `chromeRenderers` | {'int': 2778} |
| `chromeTabs` | {'int': 2778} |
| `chromeTabsProbedProfiles` | {'int': 2778} |
| `chromeUtilityPssKb` | {'int': 2778} |
| `desktopPssKb` | {'int': 2778} |
| `hostPssKb` | {'int': 2778} |
| `kind` | {'str': 2778} |
| `memAvailableKb` | {'int': 2778} |
| `memTotalKb` | {'int': 2778} |
| `otherPssKb` | {'int': 2778} |
| `processes` | {'int': 2778} |
| `pssFallbackProcesses` | {'int': 2778} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2778} |
| `boundedLogPssKb` | {'int': 2778} |
| `boxNodeOtherPssKb` | {'int': 2778} |
| `cookiePersistPssKb` | {'int': 2778} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2778} |
| `execDaemonWindowProcesses` | {'int': 2778} |
| `execDaemonWindowPssKb` | {'int': 2778} |
| `kind` | {'str': 2778} |
| `playwrightServerPssKb` | {'int': 2778} |
| `playwrightWorkerPssKb` | {'int': 2778} |
| `sandHostPssKb` | {'int': 2778} |
| `sessionSyncPssKb` | {'int': 2778} |
| `supervisorPssKb` | {'int': 2778} |
| `uaGovernorPssKb` | {'int': 2778} |
| `unrecognizedNodeProcesses` | {'int': 2778} |
| `unrecognizedNodePssKb` | {'int': 2778} |
| `webBotAuthPssKb` | {'int': 2778} |
| `windowRouterPssKb` | {'int': 2778} |
| `xfcePanelPssKb` | {'int': 2778} |
| `xvfbPssKb` | {'int': 2778} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 681} |
| `kind` | {'str': 681} |
| `source` | {'str': 681} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2778 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
