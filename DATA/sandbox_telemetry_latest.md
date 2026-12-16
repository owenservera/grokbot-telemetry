# sandbox_telemetry_parse — 2026-12-16 16:43:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3818543 lines=8328
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3723 |
| `process_role_sample` | 3723 |
| `store_fuse_start` | 872 |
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
| `chromeBrowserPssKb` | {'int': 3723} |
| `chromeGpuPssKb` | {'int': 3723} |
| `chromeOtherPssKb` | {'int': 3723} |
| `chromeProcesses` | {'int': 3723} |
| `chromeProfiles` | {'int': 3723} |
| `chromeRendererMaxPssKb` | {'int': 3723} |
| `chromeRendererPssKb` | {'int': 3723} |
| `chromeRenderers` | {'int': 3723} |
| `chromeTabs` | {'int': 3723} |
| `chromeTabsProbedProfiles` | {'int': 3723} |
| `chromeUtilityPssKb` | {'int': 3723} |
| `desktopPssKb` | {'int': 3723} |
| `hostPssKb` | {'int': 3723} |
| `kind` | {'str': 3723} |
| `memAvailableKb` | {'int': 3723} |
| `memTotalKb` | {'int': 3723} |
| `otherPssKb` | {'int': 3723} |
| `processes` | {'int': 3723} |
| `pssFallbackProcesses` | {'int': 3723} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3723} |
| `boundedLogPssKb` | {'int': 3723} |
| `boxNodeOtherPssKb` | {'int': 3723} |
| `cookiePersistPssKb` | {'int': 3723} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3723} |
| `execDaemonWindowProcesses` | {'int': 3723} |
| `execDaemonWindowPssKb` | {'int': 3723} |
| `kind` | {'str': 3723} |
| `playwrightServerPssKb` | {'int': 3723} |
| `playwrightWorkerPssKb` | {'int': 3723} |
| `sandHostPssKb` | {'int': 3723} |
| `sessionSyncPssKb` | {'int': 3723} |
| `supervisorPssKb` | {'int': 3723} |
| `uaGovernorPssKb` | {'int': 3723} |
| `unrecognizedNodeProcesses` | {'int': 3723} |
| `unrecognizedNodePssKb` | {'int': 3723} |
| `webBotAuthPssKb` | {'int': 3723} |
| `windowRouterPssKb` | {'int': 3723} |
| `xfcePanelPssKb` | {'int': 3723} |
| `xvfbPssKb` | {'int': 3723} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 872} |
| `kind` | {'str': 872} |
| `source` | {'str': 872} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3723 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
