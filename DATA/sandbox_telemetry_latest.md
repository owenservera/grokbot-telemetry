# sandbox_telemetry_parse — 2026-12-22 01:09:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7088606 lines=15371
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6917 |
| `process_role_sample` | 6917 |
| `store_fuse_start` | 1525 |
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
| `chromeBrowserPssKb` | {'int': 6917} |
| `chromeGpuPssKb` | {'int': 6917} |
| `chromeOtherPssKb` | {'int': 6917} |
| `chromeProcesses` | {'int': 6917} |
| `chromeProfiles` | {'int': 6917} |
| `chromeRendererMaxPssKb` | {'int': 6917} |
| `chromeRendererPssKb` | {'int': 6917} |
| `chromeRenderers` | {'int': 6917} |
| `chromeTabs` | {'int': 6917} |
| `chromeTabsProbedProfiles` | {'int': 6917} |
| `chromeUtilityPssKb` | {'int': 6917} |
| `desktopPssKb` | {'int': 6917} |
| `hostPssKb` | {'int': 6917} |
| `kind` | {'str': 6917} |
| `memAvailableKb` | {'int': 6917} |
| `memTotalKb` | {'int': 6917} |
| `otherPssKb` | {'int': 6917} |
| `processes` | {'int': 6917} |
| `pssFallbackProcesses` | {'int': 6917} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6917} |
| `boundedLogPssKb` | {'int': 6917} |
| `boxNodeOtherPssKb` | {'int': 6917} |
| `cookiePersistPssKb` | {'int': 6917} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6917} |
| `execDaemonWindowProcesses` | {'int': 6917} |
| `execDaemonWindowPssKb` | {'int': 6917} |
| `kind` | {'str': 6917} |
| `playwrightServerPssKb` | {'int': 6917} |
| `playwrightWorkerPssKb` | {'int': 6917} |
| `sandHostPssKb` | {'int': 6917} |
| `sessionSyncPssKb` | {'int': 6917} |
| `supervisorPssKb` | {'int': 6917} |
| `uaGovernorPssKb` | {'int': 6917} |
| `unrecognizedNodeProcesses` | {'int': 6917} |
| `unrecognizedNodePssKb` | {'int': 6917} |
| `webBotAuthPssKb` | {'int': 6917} |
| `windowRouterPssKb` | {'int': 6917} |
| `xfcePanelPssKb` | {'int': 6917} |
| `xvfbPssKb` | {'int': 6917} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1525} |
| `kind` | {'str': 1525} |
| `source` | {'str': 1525} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6917 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
