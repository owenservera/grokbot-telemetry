# sandbox_telemetry_parse — 2026-12-22 23:41:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8001505 lines=17364
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7805 |
| `process_role_sample` | 7805 |
| `store_fuse_start` | 1742 |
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

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7805} |
| `boundedLogPssKb` | {'int': 7805} |
| `boxNodeOtherPssKb` | {'int': 7805} |
| `cookiePersistPssKb` | {'int': 7805} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7805} |
| `execDaemonWindowProcesses` | {'int': 7805} |
| `execDaemonWindowPssKb` | {'int': 7805} |
| `kind` | {'str': 7805} |
| `playwrightServerPssKb` | {'int': 7805} |
| `playwrightWorkerPssKb` | {'int': 7805} |
| `sandHostPssKb` | {'int': 7805} |
| `sessionSyncPssKb` | {'int': 7805} |
| `supervisorPssKb` | {'int': 7805} |
| `uaGovernorPssKb` | {'int': 7805} |
| `unrecognizedNodeProcesses` | {'int': 7805} |
| `unrecognizedNodePssKb` | {'int': 7805} |
| `webBotAuthPssKb` | {'int': 7805} |
| `windowRouterPssKb` | {'int': 7805} |
| `xfcePanelPssKb` | {'int': 7805} |
| `xvfbPssKb` | {'int': 7805} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1742} |
| `kind` | {'str': 1742} |
| `source` | {'str': 1742} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7805 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
