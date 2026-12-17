# sandbox_telemetry_parse — 2026-12-17 21:27:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5141023 lines=11162
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5012 |
| `process_role_sample` | 5012 |
| `store_fuse_start` | 1128 |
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
| `chromeBrowserPssKb` | {'int': 5012} |
| `chromeGpuPssKb` | {'int': 5012} |
| `chromeOtherPssKb` | {'int': 5012} |
| `chromeProcesses` | {'int': 5012} |
| `chromeProfiles` | {'int': 5012} |
| `chromeRendererMaxPssKb` | {'int': 5012} |
| `chromeRendererPssKb` | {'int': 5012} |
| `chromeRenderers` | {'int': 5012} |
| `chromeTabs` | {'int': 5012} |
| `chromeTabsProbedProfiles` | {'int': 5012} |
| `chromeUtilityPssKb` | {'int': 5012} |
| `desktopPssKb` | {'int': 5012} |
| `hostPssKb` | {'int': 5012} |
| `kind` | {'str': 5012} |
| `memAvailableKb` | {'int': 5012} |
| `memTotalKb` | {'int': 5012} |
| `otherPssKb` | {'int': 5012} |
| `processes` | {'int': 5012} |
| `pssFallbackProcesses` | {'int': 5012} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5012} |
| `boundedLogPssKb` | {'int': 5012} |
| `boxNodeOtherPssKb` | {'int': 5012} |
| `cookiePersistPssKb` | {'int': 5012} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5012} |
| `execDaemonWindowProcesses` | {'int': 5012} |
| `execDaemonWindowPssKb` | {'int': 5012} |
| `kind` | {'str': 5012} |
| `playwrightServerPssKb` | {'int': 5012} |
| `playwrightWorkerPssKb` | {'int': 5012} |
| `sandHostPssKb` | {'int': 5012} |
| `sessionSyncPssKb` | {'int': 5012} |
| `supervisorPssKb` | {'int': 5012} |
| `uaGovernorPssKb` | {'int': 5012} |
| `unrecognizedNodeProcesses` | {'int': 5012} |
| `unrecognizedNodePssKb` | {'int': 5012} |
| `webBotAuthPssKb` | {'int': 5012} |
| `windowRouterPssKb` | {'int': 5012} |
| `xfcePanelPssKb` | {'int': 5012} |
| `xvfbPssKb` | {'int': 5012} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1128} |
| `kind` | {'str': 1128} |
| `source` | {'str': 1128} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5012 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
