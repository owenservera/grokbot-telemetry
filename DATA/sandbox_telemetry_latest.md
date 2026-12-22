# sandbox_telemetry_parse — 2026-12-22 02:21:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7137778 lines=15479
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6965 |
| `process_role_sample` | 6965 |
| `store_fuse_start` | 1537 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6965} |
| `chromeGpuPssKb` | {'int': 6965} |
| `chromeOtherPssKb` | {'int': 6965} |
| `chromeProcesses` | {'int': 6965} |
| `chromeProfiles` | {'int': 6965} |
| `chromeRendererMaxPssKb` | {'int': 6965} |
| `chromeRendererPssKb` | {'int': 6965} |
| `chromeRenderers` | {'int': 6965} |
| `chromeTabs` | {'int': 6965} |
| `chromeTabsProbedProfiles` | {'int': 6965} |
| `chromeUtilityPssKb` | {'int': 6965} |
| `desktopPssKb` | {'int': 6965} |
| `hostPssKb` | {'int': 6965} |
| `kind` | {'str': 6965} |
| `memAvailableKb` | {'int': 6965} |
| `memTotalKb` | {'int': 6965} |
| `otherPssKb` | {'int': 6965} |
| `processes` | {'int': 6965} |
| `pssFallbackProcesses` | {'int': 6965} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6965} |
| `boundedLogPssKb` | {'int': 6965} |
| `boxNodeOtherPssKb` | {'int': 6965} |
| `cookiePersistPssKb` | {'int': 6965} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6965} |
| `execDaemonWindowProcesses` | {'int': 6965} |
| `execDaemonWindowPssKb` | {'int': 6965} |
| `kind` | {'str': 6965} |
| `playwrightServerPssKb` | {'int': 6965} |
| `playwrightWorkerPssKb` | {'int': 6965} |
| `sandHostPssKb` | {'int': 6965} |
| `sessionSyncPssKb` | {'int': 6965} |
| `supervisorPssKb` | {'int': 6965} |
| `uaGovernorPssKb` | {'int': 6965} |
| `unrecognizedNodeProcesses` | {'int': 6965} |
| `unrecognizedNodePssKb` | {'int': 6965} |
| `webBotAuthPssKb` | {'int': 6965} |
| `windowRouterPssKb` | {'int': 6965} |
| `xfcePanelPssKb` | {'int': 6965} |
| `xvfbPssKb` | {'int': 6965} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1537} |
| `kind` | {'str': 1537} |
| `source` | {'str': 1537} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6965 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
