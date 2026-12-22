# sandbox_telemetry_parse — 2026-12-22 13:58:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7618143 lines=16524
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7433 |
| `process_role_sample` | 7433 |
| `store_fuse_start` | 1646 |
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
| `chromeBrowserPssKb` | {'int': 7433} |
| `chromeGpuPssKb` | {'int': 7433} |
| `chromeOtherPssKb` | {'int': 7433} |
| `chromeProcesses` | {'int': 7433} |
| `chromeProfiles` | {'int': 7433} |
| `chromeRendererMaxPssKb` | {'int': 7433} |
| `chromeRendererPssKb` | {'int': 7433} |
| `chromeRenderers` | {'int': 7433} |
| `chromeTabs` | {'int': 7433} |
| `chromeTabsProbedProfiles` | {'int': 7433} |
| `chromeUtilityPssKb` | {'int': 7433} |
| `desktopPssKb` | {'int': 7433} |
| `hostPssKb` | {'int': 7433} |
| `kind` | {'str': 7433} |
| `memAvailableKb` | {'int': 7433} |
| `memTotalKb` | {'int': 7433} |
| `otherPssKb` | {'int': 7433} |
| `processes` | {'int': 7433} |
| `pssFallbackProcesses` | {'int': 7433} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7433} |
| `boundedLogPssKb` | {'int': 7433} |
| `boxNodeOtherPssKb` | {'int': 7433} |
| `cookiePersistPssKb` | {'int': 7433} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7433} |
| `execDaemonWindowProcesses` | {'int': 7433} |
| `execDaemonWindowPssKb` | {'int': 7433} |
| `kind` | {'str': 7433} |
| `playwrightServerPssKb` | {'int': 7433} |
| `playwrightWorkerPssKb` | {'int': 7433} |
| `sandHostPssKb` | {'int': 7433} |
| `sessionSyncPssKb` | {'int': 7433} |
| `supervisorPssKb` | {'int': 7433} |
| `uaGovernorPssKb` | {'int': 7433} |
| `unrecognizedNodeProcesses` | {'int': 7433} |
| `unrecognizedNodePssKb` | {'int': 7433} |
| `webBotAuthPssKb` | {'int': 7433} |
| `windowRouterPssKb` | {'int': 7433} |
| `xfcePanelPssKb` | {'int': 7433} |
| `xvfbPssKb` | {'int': 7433} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1646} |
| `kind` | {'str': 1646} |
| `source` | {'str': 1646} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7433 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
