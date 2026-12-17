# sandbox_telemetry_parse — 2026-12-17 06:34:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4460668 lines=9701
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4349 |
| `process_role_sample` | 4349 |
| `store_fuse_start` | 993 |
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
| `chromeBrowserPssKb` | {'int': 4349} |
| `chromeGpuPssKb` | {'int': 4349} |
| `chromeOtherPssKb` | {'int': 4349} |
| `chromeProcesses` | {'int': 4349} |
| `chromeProfiles` | {'int': 4349} |
| `chromeRendererMaxPssKb` | {'int': 4349} |
| `chromeRendererPssKb` | {'int': 4349} |
| `chromeRenderers` | {'int': 4349} |
| `chromeTabs` | {'int': 4349} |
| `chromeTabsProbedProfiles` | {'int': 4349} |
| `chromeUtilityPssKb` | {'int': 4349} |
| `desktopPssKb` | {'int': 4349} |
| `hostPssKb` | {'int': 4349} |
| `kind` | {'str': 4349} |
| `memAvailableKb` | {'int': 4349} |
| `memTotalKb` | {'int': 4349} |
| `otherPssKb` | {'int': 4349} |
| `processes` | {'int': 4349} |
| `pssFallbackProcesses` | {'int': 4349} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4349} |
| `boundedLogPssKb` | {'int': 4349} |
| `boxNodeOtherPssKb` | {'int': 4349} |
| `cookiePersistPssKb` | {'int': 4349} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4349} |
| `execDaemonWindowProcesses` | {'int': 4349} |
| `execDaemonWindowPssKb` | {'int': 4349} |
| `kind` | {'str': 4349} |
| `playwrightServerPssKb` | {'int': 4349} |
| `playwrightWorkerPssKb` | {'int': 4349} |
| `sandHostPssKb` | {'int': 4349} |
| `sessionSyncPssKb` | {'int': 4349} |
| `supervisorPssKb` | {'int': 4349} |
| `uaGovernorPssKb` | {'int': 4349} |
| `unrecognizedNodeProcesses` | {'int': 4349} |
| `unrecognizedNodePssKb` | {'int': 4349} |
| `webBotAuthPssKb` | {'int': 4349} |
| `windowRouterPssKb` | {'int': 4349} |
| `xfcePanelPssKb` | {'int': 4349} |
| `xvfbPssKb` | {'int': 4349} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 993} |
| `kind` | {'str': 993} |
| `source` | {'str': 993} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4349 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
