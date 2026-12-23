# sandbox_telemetry_parse — 2026-12-23 07:25:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8350470 lines=18101
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8146 |
| `process_role_sample` | 8146 |
| `store_fuse_start` | 1797 |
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
| `chromeBrowserPssKb` | {'int': 8146} |
| `chromeGpuPssKb` | {'int': 8146} |
| `chromeOtherPssKb` | {'int': 8146} |
| `chromeProcesses` | {'int': 8146} |
| `chromeProfiles` | {'int': 8146} |
| `chromeRendererMaxPssKb` | {'int': 8146} |
| `chromeRendererPssKb` | {'int': 8146} |
| `chromeRenderers` | {'int': 8146} |
| `chromeTabs` | {'int': 8146} |
| `chromeTabsProbedProfiles` | {'int': 8146} |
| `chromeUtilityPssKb` | {'int': 8146} |
| `desktopPssKb` | {'int': 8146} |
| `hostPssKb` | {'int': 8146} |
| `kind` | {'str': 8146} |
| `memAvailableKb` | {'int': 8146} |
| `memTotalKb` | {'int': 8146} |
| `otherPssKb` | {'int': 8146} |
| `processes` | {'int': 8146} |
| `pssFallbackProcesses` | {'int': 8146} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8146} |
| `boundedLogPssKb` | {'int': 8146} |
| `boxNodeOtherPssKb` | {'int': 8146} |
| `cookiePersistPssKb` | {'int': 8146} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8146} |
| `execDaemonWindowProcesses` | {'int': 8146} |
| `execDaemonWindowPssKb` | {'int': 8146} |
| `kind` | {'str': 8146} |
| `playwrightServerPssKb` | {'int': 8146} |
| `playwrightWorkerPssKb` | {'int': 8146} |
| `sandHostPssKb` | {'int': 8146} |
| `sessionSyncPssKb` | {'int': 8146} |
| `supervisorPssKb` | {'int': 8146} |
| `uaGovernorPssKb` | {'int': 8146} |
| `unrecognizedNodeProcesses` | {'int': 8146} |
| `unrecognizedNodePssKb` | {'int': 8146} |
| `webBotAuthPssKb` | {'int': 8146} |
| `windowRouterPssKb` | {'int': 8146} |
| `xfcePanelPssKb` | {'int': 8146} |
| `xvfbPssKb` | {'int': 8146} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1797} |
| `kind` | {'str': 1797} |
| `source` | {'str': 1797} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8146 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
