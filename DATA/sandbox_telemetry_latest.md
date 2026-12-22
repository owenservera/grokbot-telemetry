# sandbox_telemetry_parse — 2026-12-22 10:35:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7480315 lines=16225
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7299 |
| `process_role_sample` | 7299 |
| `store_fuse_start` | 1615 |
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
| `chromeBrowserPssKb` | {'int': 7299} |
| `chromeGpuPssKb` | {'int': 7299} |
| `chromeOtherPssKb` | {'int': 7299} |
| `chromeProcesses` | {'int': 7299} |
| `chromeProfiles` | {'int': 7299} |
| `chromeRendererMaxPssKb` | {'int': 7299} |
| `chromeRendererPssKb` | {'int': 7299} |
| `chromeRenderers` | {'int': 7299} |
| `chromeTabs` | {'int': 7299} |
| `chromeTabsProbedProfiles` | {'int': 7299} |
| `chromeUtilityPssKb` | {'int': 7299} |
| `desktopPssKb` | {'int': 7299} |
| `hostPssKb` | {'int': 7299} |
| `kind` | {'str': 7299} |
| `memAvailableKb` | {'int': 7299} |
| `memTotalKb` | {'int': 7299} |
| `otherPssKb` | {'int': 7299} |
| `processes` | {'int': 7299} |
| `pssFallbackProcesses` | {'int': 7299} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7299} |
| `boundedLogPssKb` | {'int': 7299} |
| `boxNodeOtherPssKb` | {'int': 7299} |
| `cookiePersistPssKb` | {'int': 7299} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7299} |
| `execDaemonWindowProcesses` | {'int': 7299} |
| `execDaemonWindowPssKb` | {'int': 7299} |
| `kind` | {'str': 7299} |
| `playwrightServerPssKb` | {'int': 7299} |
| `playwrightWorkerPssKb` | {'int': 7299} |
| `sandHostPssKb` | {'int': 7299} |
| `sessionSyncPssKb` | {'int': 7299} |
| `supervisorPssKb` | {'int': 7299} |
| `uaGovernorPssKb` | {'int': 7299} |
| `unrecognizedNodeProcesses` | {'int': 7299} |
| `unrecognizedNodePssKb` | {'int': 7299} |
| `webBotAuthPssKb` | {'int': 7299} |
| `windowRouterPssKb` | {'int': 7299} |
| `xfcePanelPssKb` | {'int': 7299} |
| `xvfbPssKb` | {'int': 7299} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1615} |
| `kind` | {'str': 1615} |
| `source` | {'str': 1615} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7299 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
