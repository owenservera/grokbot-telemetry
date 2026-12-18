# sandbox_telemetry_parse — 2026-12-18 20:25:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6114011 lines=13269
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5963 |
| `process_role_sample` | 5963 |
| `store_fuse_start` | 1333 |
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
| `chromeBrowserPssKb` | {'int': 5963} |
| `chromeGpuPssKb` | {'int': 5963} |
| `chromeOtherPssKb` | {'int': 5963} |
| `chromeProcesses` | {'int': 5963} |
| `chromeProfiles` | {'int': 5963} |
| `chromeRendererMaxPssKb` | {'int': 5963} |
| `chromeRendererPssKb` | {'int': 5963} |
| `chromeRenderers` | {'int': 5963} |
| `chromeTabs` | {'int': 5963} |
| `chromeTabsProbedProfiles` | {'int': 5963} |
| `chromeUtilityPssKb` | {'int': 5963} |
| `desktopPssKb` | {'int': 5963} |
| `hostPssKb` | {'int': 5963} |
| `kind` | {'str': 5963} |
| `memAvailableKb` | {'int': 5963} |
| `memTotalKb` | {'int': 5963} |
| `otherPssKb` | {'int': 5963} |
| `processes` | {'int': 5963} |
| `pssFallbackProcesses` | {'int': 5963} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5963} |
| `boundedLogPssKb` | {'int': 5963} |
| `boxNodeOtherPssKb` | {'int': 5963} |
| `cookiePersistPssKb` | {'int': 5963} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5963} |
| `execDaemonWindowProcesses` | {'int': 5963} |
| `execDaemonWindowPssKb` | {'int': 5963} |
| `kind` | {'str': 5963} |
| `playwrightServerPssKb` | {'int': 5963} |
| `playwrightWorkerPssKb` | {'int': 5963} |
| `sandHostPssKb` | {'int': 5963} |
| `sessionSyncPssKb` | {'int': 5963} |
| `supervisorPssKb` | {'int': 5963} |
| `uaGovernorPssKb` | {'int': 5963} |
| `unrecognizedNodeProcesses` | {'int': 5963} |
| `unrecognizedNodePssKb` | {'int': 5963} |
| `webBotAuthPssKb` | {'int': 5963} |
| `windowRouterPssKb` | {'int': 5963} |
| `xfcePanelPssKb` | {'int': 5963} |
| `xvfbPssKb` | {'int': 5963} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1333} |
| `kind` | {'str': 1333} |
| `source` | {'str': 1333} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5963 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
