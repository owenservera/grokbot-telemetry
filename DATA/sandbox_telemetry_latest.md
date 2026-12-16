# sandbox_telemetry_parse — 2026-12-16 16:58:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3833721 lines=8358
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3738 |
| `process_role_sample` | 3738 |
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
| `chromeBrowserPssKb` | {'int': 3738} |
| `chromeGpuPssKb` | {'int': 3738} |
| `chromeOtherPssKb` | {'int': 3738} |
| `chromeProcesses` | {'int': 3738} |
| `chromeProfiles` | {'int': 3738} |
| `chromeRendererMaxPssKb` | {'int': 3738} |
| `chromeRendererPssKb` | {'int': 3738} |
| `chromeRenderers` | {'int': 3738} |
| `chromeTabs` | {'int': 3738} |
| `chromeTabsProbedProfiles` | {'int': 3738} |
| `chromeUtilityPssKb` | {'int': 3738} |
| `desktopPssKb` | {'int': 3738} |
| `hostPssKb` | {'int': 3738} |
| `kind` | {'str': 3738} |
| `memAvailableKb` | {'int': 3738} |
| `memTotalKb` | {'int': 3738} |
| `otherPssKb` | {'int': 3738} |
| `processes` | {'int': 3738} |
| `pssFallbackProcesses` | {'int': 3738} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3738} |
| `boundedLogPssKb` | {'int': 3738} |
| `boxNodeOtherPssKb` | {'int': 3738} |
| `cookiePersistPssKb` | {'int': 3738} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3738} |
| `execDaemonWindowProcesses` | {'int': 3738} |
| `execDaemonWindowPssKb` | {'int': 3738} |
| `kind` | {'str': 3738} |
| `playwrightServerPssKb` | {'int': 3738} |
| `playwrightWorkerPssKb` | {'int': 3738} |
| `sandHostPssKb` | {'int': 3738} |
| `sessionSyncPssKb` | {'int': 3738} |
| `supervisorPssKb` | {'int': 3738} |
| `uaGovernorPssKb` | {'int': 3738} |
| `unrecognizedNodeProcesses` | {'int': 3738} |
| `unrecognizedNodePssKb` | {'int': 3738} |
| `webBotAuthPssKb` | {'int': 3738} |
| `windowRouterPssKb` | {'int': 3738} |
| `xfcePanelPssKb` | {'int': 3738} |
| `xvfbPssKb` | {'int': 3738} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 872} |
| `kind` | {'str': 872} |
| `source` | {'str': 872} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3738 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
