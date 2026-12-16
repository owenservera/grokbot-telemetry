# sandbox_telemetry_parse — 2026-12-16 13:43:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3673445 lines=8024
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3581 |
| `process_role_sample` | 3581 |
| `store_fuse_start` | 852 |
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
| `chromeBrowserPssKb` | {'int': 3581} |
| `chromeGpuPssKb` | {'int': 3581} |
| `chromeOtherPssKb` | {'int': 3581} |
| `chromeProcesses` | {'int': 3581} |
| `chromeProfiles` | {'int': 3581} |
| `chromeRendererMaxPssKb` | {'int': 3581} |
| `chromeRendererPssKb` | {'int': 3581} |
| `chromeRenderers` | {'int': 3581} |
| `chromeTabs` | {'int': 3581} |
| `chromeTabsProbedProfiles` | {'int': 3581} |
| `chromeUtilityPssKb` | {'int': 3581} |
| `desktopPssKb` | {'int': 3581} |
| `hostPssKb` | {'int': 3581} |
| `kind` | {'str': 3581} |
| `memAvailableKb` | {'int': 3581} |
| `memTotalKb` | {'int': 3581} |
| `otherPssKb` | {'int': 3581} |
| `processes` | {'int': 3581} |
| `pssFallbackProcesses` | {'int': 3581} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3581} |
| `boundedLogPssKb` | {'int': 3581} |
| `boxNodeOtherPssKb` | {'int': 3581} |
| `cookiePersistPssKb` | {'int': 3581} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3581} |
| `execDaemonWindowProcesses` | {'int': 3581} |
| `execDaemonWindowPssKb` | {'int': 3581} |
| `kind` | {'str': 3581} |
| `playwrightServerPssKb` | {'int': 3581} |
| `playwrightWorkerPssKb` | {'int': 3581} |
| `sandHostPssKb` | {'int': 3581} |
| `sessionSyncPssKb` | {'int': 3581} |
| `supervisorPssKb` | {'int': 3581} |
| `uaGovernorPssKb` | {'int': 3581} |
| `unrecognizedNodeProcesses` | {'int': 3581} |
| `unrecognizedNodePssKb` | {'int': 3581} |
| `webBotAuthPssKb` | {'int': 3581} |
| `windowRouterPssKb` | {'int': 3581} |
| `xfcePanelPssKb` | {'int': 3581} |
| `xvfbPssKb` | {'int': 3581} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 852} |
| `kind` | {'str': 852} |
| `source` | {'str': 852} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3581 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
