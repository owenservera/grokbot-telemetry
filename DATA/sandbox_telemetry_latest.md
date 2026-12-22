# sandbox_telemetry_parse — 2026-12-22 06:51:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7333968 lines=15904
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7157 |
| `process_role_sample` | 7157 |
| `store_fuse_start` | 1578 |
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
| `chromeBrowserPssKb` | {'int': 7157} |
| `chromeGpuPssKb` | {'int': 7157} |
| `chromeOtherPssKb` | {'int': 7157} |
| `chromeProcesses` | {'int': 7157} |
| `chromeProfiles` | {'int': 7157} |
| `chromeRendererMaxPssKb` | {'int': 7157} |
| `chromeRendererPssKb` | {'int': 7157} |
| `chromeRenderers` | {'int': 7157} |
| `chromeTabs` | {'int': 7157} |
| `chromeTabsProbedProfiles` | {'int': 7157} |
| `chromeUtilityPssKb` | {'int': 7157} |
| `desktopPssKb` | {'int': 7157} |
| `hostPssKb` | {'int': 7157} |
| `kind` | {'str': 7157} |
| `memAvailableKb` | {'int': 7157} |
| `memTotalKb` | {'int': 7157} |
| `otherPssKb` | {'int': 7157} |
| `processes` | {'int': 7157} |
| `pssFallbackProcesses` | {'int': 7157} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7157} |
| `boundedLogPssKb` | {'int': 7157} |
| `boxNodeOtherPssKb` | {'int': 7157} |
| `cookiePersistPssKb` | {'int': 7157} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7157} |
| `execDaemonWindowProcesses` | {'int': 7157} |
| `execDaemonWindowPssKb` | {'int': 7157} |
| `kind` | {'str': 7157} |
| `playwrightServerPssKb` | {'int': 7157} |
| `playwrightWorkerPssKb` | {'int': 7157} |
| `sandHostPssKb` | {'int': 7157} |
| `sessionSyncPssKb` | {'int': 7157} |
| `supervisorPssKb` | {'int': 7157} |
| `uaGovernorPssKb` | {'int': 7157} |
| `unrecognizedNodeProcesses` | {'int': 7157} |
| `unrecognizedNodePssKb` | {'int': 7157} |
| `webBotAuthPssKb` | {'int': 7157} |
| `windowRouterPssKb` | {'int': 7157} |
| `xfcePanelPssKb` | {'int': 7157} |
| `xvfbPssKb` | {'int': 7157} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1578} |
| `kind` | {'str': 1578} |
| `source` | {'str': 1578} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7157 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
