# sandbox_telemetry_parse — 2026-12-22 22:01:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7937389 lines=17221
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7743 |
| `process_role_sample` | 7743 |
| `store_fuse_start` | 1723 |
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
| `chromeBrowserPssKb` | {'int': 7743} |
| `chromeGpuPssKb` | {'int': 7743} |
| `chromeOtherPssKb` | {'int': 7743} |
| `chromeProcesses` | {'int': 7743} |
| `chromeProfiles` | {'int': 7743} |
| `chromeRendererMaxPssKb` | {'int': 7743} |
| `chromeRendererPssKb` | {'int': 7743} |
| `chromeRenderers` | {'int': 7743} |
| `chromeTabs` | {'int': 7743} |
| `chromeTabsProbedProfiles` | {'int': 7743} |
| `chromeUtilityPssKb` | {'int': 7743} |
| `desktopPssKb` | {'int': 7743} |
| `hostPssKb` | {'int': 7743} |
| `kind` | {'str': 7743} |
| `memAvailableKb` | {'int': 7743} |
| `memTotalKb` | {'int': 7743} |
| `otherPssKb` | {'int': 7743} |
| `processes` | {'int': 7743} |
| `pssFallbackProcesses` | {'int': 7743} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7743} |
| `boundedLogPssKb` | {'int': 7743} |
| `boxNodeOtherPssKb` | {'int': 7743} |
| `cookiePersistPssKb` | {'int': 7743} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7743} |
| `execDaemonWindowProcesses` | {'int': 7743} |
| `execDaemonWindowPssKb` | {'int': 7743} |
| `kind` | {'str': 7743} |
| `playwrightServerPssKb` | {'int': 7743} |
| `playwrightWorkerPssKb` | {'int': 7743} |
| `sandHostPssKb` | {'int': 7743} |
| `sessionSyncPssKb` | {'int': 7743} |
| `supervisorPssKb` | {'int': 7743} |
| `uaGovernorPssKb` | {'int': 7743} |
| `unrecognizedNodeProcesses` | {'int': 7743} |
| `unrecognizedNodePssKb` | {'int': 7743} |
| `webBotAuthPssKb` | {'int': 7743} |
| `windowRouterPssKb` | {'int': 7743} |
| `xfcePanelPssKb` | {'int': 7743} |
| `xvfbPssKb` | {'int': 7743} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1723} |
| `kind` | {'str': 1723} |
| `source` | {'str': 1723} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7743 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
