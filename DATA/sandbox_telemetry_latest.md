# sandbox_telemetry_parse — 2026-12-18 06:54:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5554201 lines=12049
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5416 |
| `process_role_sample` | 5416 |
| `store_fuse_start` | 1207 |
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
| `chromeBrowserPssKb` | {'int': 5416} |
| `chromeGpuPssKb` | {'int': 5416} |
| `chromeOtherPssKb` | {'int': 5416} |
| `chromeProcesses` | {'int': 5416} |
| `chromeProfiles` | {'int': 5416} |
| `chromeRendererMaxPssKb` | {'int': 5416} |
| `chromeRendererPssKb` | {'int': 5416} |
| `chromeRenderers` | {'int': 5416} |
| `chromeTabs` | {'int': 5416} |
| `chromeTabsProbedProfiles` | {'int': 5416} |
| `chromeUtilityPssKb` | {'int': 5416} |
| `desktopPssKb` | {'int': 5416} |
| `hostPssKb` | {'int': 5416} |
| `kind` | {'str': 5416} |
| `memAvailableKb` | {'int': 5416} |
| `memTotalKb` | {'int': 5416} |
| `otherPssKb` | {'int': 5416} |
| `processes` | {'int': 5416} |
| `pssFallbackProcesses` | {'int': 5416} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5416} |
| `boundedLogPssKb` | {'int': 5416} |
| `boxNodeOtherPssKb` | {'int': 5416} |
| `cookiePersistPssKb` | {'int': 5416} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5416} |
| `execDaemonWindowProcesses` | {'int': 5416} |
| `execDaemonWindowPssKb` | {'int': 5416} |
| `kind` | {'str': 5416} |
| `playwrightServerPssKb` | {'int': 5416} |
| `playwrightWorkerPssKb` | {'int': 5416} |
| `sandHostPssKb` | {'int': 5416} |
| `sessionSyncPssKb` | {'int': 5416} |
| `supervisorPssKb` | {'int': 5416} |
| `uaGovernorPssKb` | {'int': 5416} |
| `unrecognizedNodeProcesses` | {'int': 5416} |
| `unrecognizedNodePssKb` | {'int': 5416} |
| `webBotAuthPssKb` | {'int': 5416} |
| `windowRouterPssKb` | {'int': 5416} |
| `xfcePanelPssKb` | {'int': 5416} |
| `xvfbPssKb` | {'int': 5416} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1207} |
| `kind` | {'str': 1207} |
| `source` | {'str': 1207} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5416 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
